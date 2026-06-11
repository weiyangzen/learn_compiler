# Research: sources/bpf-next/drivers/mfd/khadas-mcu.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/khadas-mcu.c`
Purpose: Khadas MCU core over I2C/regmap, primarily exposing user-memory and optional fan-control child devices.  
Important symbols/configuration: `khadas_mcu_reg_volatile()` and `khadas_mcu_reg_writeable()` define the register policy; `khadas_mcu_probe()` always adds `"khadas-mcu-user-mem"` and conditionally adds `"khadas-mcu-fan-ctrl"` if DT has `#cooling-cells`.  
Dependencies/integration: pure devm I2C/regmap/MFD flow, matched from DT `"khadas,mcu"`.  
Risks/study notes: functionality here is thin; most behavior is delegated to children, so register access policy is the main thing to verify.
