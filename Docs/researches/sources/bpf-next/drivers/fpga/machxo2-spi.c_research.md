# Research: sources/bpf-next/drivers/fpga/machxo2-spi.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/machxo2-spi.c`
- Purpose: FPGA manager driver for Lattice MachXO2 over slave SPI.
- Important symbols: command opcodes/macros, status parsing (`get_status()`, `wait_until_not_busy()`), cleanup path `machxo2_cleanup()`, manager ops `machxo2_write_init/write/write_complete`.
- Dependencies: SPI core, FPGA manager framework, OF/SPI matching.
- Integration role: Another concrete low-level manager implementation, using page-based SPI programming (`MACHXO2_PAGE_SIZE` = 16 bytes) and refresh/program-done commands.
- Risks: Payload must be a multiple of 16 bytes or write fails. Busy polling is loop-count based, not elapsed-time based; timing margins and device behavior matter.
- Study notes: The driver uses repeated `LSC_PROGINCRNV` page writes and explicit `ISC_PROGRAMDONE`/`LSC_REFRESH` finishing. Cleanup erases and refreshes on some failures.
