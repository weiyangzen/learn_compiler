# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h`
- Purpose: hardware I2C engine enums, constants, register/field declarations, request structs, and constructor/API prototypes.
- Important symbols/config: status/action enums, timing constants like `I2C_SETUP_TIME_LIMIT_*`, `I2C_HW_BUFFER_SIZE_*`, `TRANSACTION_TIMEOUT_IN_I2C_CLOCKS`, plus `struct dce_i2c_hw`, `struct dce_i2c_registers`, `struct i2c_request_transaction_data`.
- Integration role / risks / study notes: this header defines the contract used by `dce_i2c_hw.c` and ASIC register tables; the per-generation mask lists show incremental hardware features such as `SEND_RESET_LENGTH`, memory power control, and explicit `CLK_EN`.
