# Research: sources/binutils-gdb/sim/ppc/hw_ide.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_ide.c`
- Purpose/integration: simplified IDE controller model with two controllers, child disk attachment, MMIO register decoding, FIFO-based sector transfer, interrupt outputs, and optional ready-delay scheduling.
- Important symbols/risks/study notes: `ide_controller`, `decode_address`, `build_address_decoder`, `setup_fifo`, `do_command`, `do_fifo_read`, `do_fifo_write`, and `hw_ide_attach_address` drive behavior; child disk geometry may be overridden by `ide-byte-count`, `ide-sector-count`, and `ide-head-count`. Risks: command set is tiny, DMA registers are mostly inert, state machine is strict and error-prone, and CHS/LBA translation correctness depends on child geometry properties.
