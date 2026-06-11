# Research: sources/bpf-next/drivers/hwmon/sbtsi_temp.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sbtsi_temp.c`
- Purpose: hwmon driver for AMD SB-TSI temperature sensors using separate integer/decimal SMBus registers.
- Important symbols: `sbtsi_reg_to_mc()` and `sbtsi_mc_to_reg()` implement 0.125 C step conversion; `ext_range_mode` shifts the logical temperature range by `49 C`; `read_order` follows the config bit that defines atomic read sequencing.
- Dependencies/config: SMBus byte data only, hwmon with writable min/max limits, OF/I2C matching.
- Integration role: probe reads `SBTSI_REG_CONFIG`, caches range/order flags, and registers one temp sensor plus thermal-zone registration support via `HWMON_C_REGISTER_TZ`.
- Risks/study notes: write path clamps after optional extended-range adjustment; input/max/min all share the same encoding helpers; read ordering is crucial to avoid torn measurements.
