# Research: sources/bpf-next/drivers/mtd/spi-nor/core.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/core.c`
- Purpose: main SPI NOR core for probe, capability selection, read/write/erase paths, register access, locking, address-mode transitions, and MTD integration.
- Important symbols/config: `spi_nor_scan()` is the top-level bring-up path; `spi_nor_setup()` selects read/program/erase commands from shared controller/flash hwcaps; `spi_nor_init_params()` builds parameters from defaults, SFDP, and fixups; `spi_nor_init()` enables octal/quad/4-byte modes; `spi_nor_read()/write()/erase()` are the MTD backends.
- Dependencies: Linux MTD core, `spi-mem` API, controller-specific `spi_nor_controller_ops`, DT properties (`broken-flash-reset`, `no-wp`, `m25p,fast-read`), and manufacturer tables/fixups declared in sibling files.
- Integration role: this file is the orchestration layer between per-chip metadata/fixups, generic SFDP parsing, controller capabilities, and the exported `spi_mem_driver`/`mtd_info` interfaces.
- Risks: stateful mode switching is delicate (`reg_proto`, octal DTR, 4-byte mode, soft reset); bounce-buffer fallback silently truncates `op.data.nbytes` to `bouncebuf_size`; parallel RWW locking depends on correct bank math and wait/wake discipline; OCTAL DTR odd-address handling uses temporary alignment shims that are easy to regress.
- Study notes: trace probe in order `spi_nor_probe() -> spi_nor_scan() -> spi_nor_init_params() -> spi_nor_setup() -> spi_nor_init() -> spi_nor_set_mtd_info()`. For I/O behavior, compare `spi_nor_read_data()/write_data()` with the octal DTR wrappers and the uniform vs non-uniform erase paths.
