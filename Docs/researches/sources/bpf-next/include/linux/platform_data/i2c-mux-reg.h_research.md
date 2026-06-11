# Research: sources/bpf-next/include/linux/platform_data/i2c-mux-reg.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-mux-reg.h`
- Platform-data for register-driven I2C muxes.
- Important symbols: `struct i2c_mux_reg_platform_data` with parent/base numbering, channel values, endianness, write-only behavior, idle value, MMIO register pointer, and register size.
- Integration role: same logical role as `i2c-mux-gpio`, but the selector lives in a memory/register window rather than GPIOs.
- Risks/study notes: raw `void __iomem *reg` plus `reg_size` means the driver depends on correctly mapped register access width and endian selection. `write_only` changes how state can be restored/read back.
