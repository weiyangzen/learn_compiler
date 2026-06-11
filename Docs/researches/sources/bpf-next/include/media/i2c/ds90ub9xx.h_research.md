# Research: sources/bpf-next/include/media/i2c/ds90ub9xx.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/i2c/ds90ub9xx.h`
Purpose: platform-data definition for DS90UB9xx FPD-Link serializers. `struct ds90ub9xx_platform_data` carries deserializer port index, an `i2c_atr` bridge pointer, and back-channel rate.  
Dependencies/integration: depends on forward declaration of `struct i2c_atr`; this is a bridge/board integration header. Risk/study note: the ATR pointer implies external lifecycle/ownership constraints not described here.
