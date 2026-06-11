# Research: sources/bpf-next/drivers/iio/dac/mcp47feb02.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/mcp47feb02.c`
- Purpose: feature-rich I2C regmap driver for a large MCP47FEBxx/MCP47FVBxx family with 1/2/4/8 channels, 8/10/12-bit resolution variants, optional EEPROM, multiple reference sources, gain, labels, and per-channel powerdown.
- Important symbols/config: exhaustive `mcp47feb02_features` tables, volatile and nonvolatile register maps, firmware-driven channel enumeration via child nodes and labels, scale tables per reference domain (`scale`/`scale_1`), and `store_eeprom` that copies current volatile settings into NV registers after EEWA polling.
- Dependencies/integration/risk: depends on I2C regmap, regulators `vdd`, optional `vref`, optional `vref1`, child-node `reg` and `label`, plus `microchip,vref-buffered` / `microchip,vref1-buffered`. Risk: there are duplicated volatile regmap ranges, several typo-prone register/address macros, and resume writes `pd_mode` bits into `MCP47FEB02_VREF_REG_ADDR`, which looks suspicious because powerdown state should not target the VREF register.
