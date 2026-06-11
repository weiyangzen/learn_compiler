# Research: sources/bpf-next/arch/arm/mach-s3c/mach-crag6410-module.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/mach-crag6410-module.c`
- Purpose: probe-time expansion-module enumerator for Cragganmore/Speyside ecosystem; declares many codec-specific `spi_board_info`, `i2c_board_info`, GPIO lookup tables, and platform-data blocks, then maps module ID/revision to those assets via `gf_mods[]`.
- Dependencies/integration: depends on I2C SMBus ID byte reads, WM831x IRQ base constants from `crag6410.h`, IRQ macros like `S3C_EINT(4)`, and gpiod lookup infrastructure. `wlf_gf_module_probe()` registers secondary codec devices and lookup tables dynamically. Risks: probe unconditionally adds some global GPIO tables before ID match, module matching uses sentinel values `0xff` and `-1` in `u8 rev` fields, and registration errors are mostly logged rather than unwound.
