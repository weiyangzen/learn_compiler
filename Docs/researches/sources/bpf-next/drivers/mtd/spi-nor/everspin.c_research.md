# Research: sources/bpf-next/drivers/mtd/spi-nor/everspin.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/everspin.c`
- Purpose: support Everspin MRAM/FRAM-like parts that look SPI-NOR-shaped but do not behave like erase-before-write flashes.
- Important symbols/config: part table sets `SPI_NOR_NO_ERASE`; small parts use `addr_nbytes = 2`; `everspin_nor_default_init()` clears `SNOR_HWCAPS_READ_FAST`.
- Dependencies: core fixup hook mechanism.
- Integration role: adapts the generic NOR stack to non-erase memories by disabling erase expectations and fast-read opcode usage.
- Risks: these parts stretch the SPI NOR abstraction; any core code assuming erase latency/protection semantics may be fragile around `SPI_NOR_NO_ERASE`.
- Study notes: watch how a simple `default_init` hook can materially change opcode selection without custom I/O routines.
