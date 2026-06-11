# Research: sources/bpf-next/drivers/mtd/spi-nor/atmel.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/atmel.c`
Purpose: Atmel/Microchip SPI NOR manufacturer backend with part table plus custom lock/unlock semantics for specific families. Important symbols: `ATMEL_SR_GLOBAL_PROTECT_MASK`, special `at25fs_*` locking ops, generic global-protection helpers, late-init fixups assigning `locking_ops`, and `atmel_nor_parts[]`. Dependencies/integration: plugs into the SPI NOR core via `spi_nor_manufacturer spi_nor_atmel`, using status-register helpers like `spi_nor_read_sr()` and `spi_nor_write_sr_and_check()`. Risks/study notes: some devices only support whole-chip unlock/lock behavior, `is_locked` is global rather than range-precise, and fixups are essential because SFDP alone does not describe these protection quirks.
