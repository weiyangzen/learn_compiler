# Research: sources/bpf-next/drivers/input/touchscreen/cyttsp_i2c.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_i2c.c`
- Purpose: I2C transport wrapper for TTSP Gen3 core.
- Important symbols: `cyttsp_i2c_read_block_data()` and `cyttsp_i2c_write_block_data()` implement the addressing scheme where bit 8 of the register address is ORed into the slave address.
- Configuration/dependencies: depends on raw I2C support (`I2C_FUNC_I2C`), shared core header, and OF compatibles `"cypress,cy8ctma340"` / `"cypress,cy8ctst341"`.
- Integration role: `probe()` verifies bus capability, calls `cyttsp_probe()` with `CY_I2C_DATA_SIZE`, and stores returned core state in client data; PM is delegated to exported `cyttsp_pm_ops`.
- Risks/study notes: transport logic assumes the device uses the alternate-address bit convention; all device-specific behavior lives in core, so failures here are almost entirely bus framing related.
