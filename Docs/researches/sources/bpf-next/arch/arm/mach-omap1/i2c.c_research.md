# Research: sources/bpf-next/arch/arm/mach-omap1/i2c.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/i2c.c`
Purpose: OMAP1 board-level I2C bus registration shim that creates `omap_i2c` platform devices, sets SoC-specific `omap_i2c_bus_platform_data`, and honors `i2c_bus=` bootargs. Important symbols: `omap_i2c_add_bus()`, `omap_register_i2c_bus()`, `omap_register_i2c_bus_cmdline()`, `i2c_pdata[]`, `OMAP_I2C_CMDLINE_SETUP`, hardcoded `OMAP1_I2C_BASE` and `INT_I2C`. Dependencies/integration: relies on pin mux via `omap_cfg_reg(I2C_SDA/I2C_SCL)`, platform device registration, and Linux I2C board-info registration. Risks/study notes: only supports `bus_id <= 1` in `omap_i2c_add_bus()` but command-line/array sizing allows up to 4 controllers, so the public API surface is broader than the actual OMAP1 implementation here; resource/device arrays are statically shared and only sized for one device.
