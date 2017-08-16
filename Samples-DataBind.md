MyHbase主要是ORM数据结构的映射，service只有简单的scanner和insert实现，如有特殊业务场景，可自行扩展。

[PO类使用注解映射到hbase](https://github.com/zoeKai/MyHbase/wiki/Samples-DataBind#ViewRecordPO)

    @HBaseTable(name = "view_record", family = "f")
    public class ViewRecordPO {
    
    	/**
    	 * 用户pin
    	 */
    	@HBaseColumn(serialize = false)
    	@Getter @Setter private String pin;
    	
    	/**
    	 * 渠道
    	 */
    	@HBaseColumn(name = "o")
    	@Getter @Setter private Integer origin;
    	
    	/**
    	 * 方法
    	 */
    	@HBaseColumn(name = "a")
    	@Getter @Setter private Integer action;
    	
    	/**
    	 * 时间戳
    	 */
    	@HBaseColumn(serialize = false)
    	@Getter @Setter private Long timestamp;
    	
    	@HBaseRowKey
    	public String createRowKey(){
    		
    		return this.pin +"_" + this.timestamp +"_"+ getRandom();
    	}
    	
        /**
         * 四位随机数
         *
         * @param random
         * @return
         */
        private String getRandom() {
        	
            Random random = new Random();
            StringBuilder str = new StringBuilder();
            for (int i = 0; i < 4; i++) {
                str.append(random.nextInt(10));
            }
            return str.toString();
        }
    	
    }

[批量写hbase](https://github.com/zoeKai/MyHbase/wiki/Samples-DataBind#insert)

    hbaseService.insert(viewRecords, ViewRecordPO.class);



[读hbase](https://github.com/zoeKai/MyHbase/wiki/Samples-DataBind#HbaseQueryInput)

    //scanner入参封装类
    public class HbaseQueryInput<T> {
    
    	@Getter @Setter private String rowKey;
    	@Getter @Setter private String startRow;
    	@Getter @Setter private String stopRow;
    	@Getter @Setter private Integer currentPage;
    	@Getter @Setter private Integer pageSize;
    	@Getter @Setter private Class<T> tableClass;
    	@Getter @Setter private FilterList filterList;
    	
    }
    //根据入参读取hbase
    HbaseQueryInput<ViewRecordVO> hi = new HbaseQueryInput<ViewRecordVO>();
    hi.setStartRow(param.getPin() + "_" + startDate);
    hi.setStopRow(param.getPin() + "_" + stopDate);
    hi.setTableClass(ViewRecordVO.class);
    HbaseOutput<ViewRecordVO> hourViewRecord = hbaseService.getScanner(hi);
    List<ViewRecordVO> rows = hourViewRecord.getRows();