# Research: sources/bpf-next/include/media/v4l2-cci.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/v4l2-cci.h`
Purpose: typed helpers for MIPI CCI register access on top of regmap. It defines width/address encoding macros (`CCI_REG8/16/...`, endianness flag), `struct cci_reg_sequence`, read/write/update/multi-write APIs, and an optional I2C regmap initializer.  
Dependencies/integration: bridges camera sensor drivers, regmap, and I2C. Risk/study note: register width is encoded into the register constant itself, so callers must consistently use the macros; mixing raw addresses with CCI helpers would be incorrect.
