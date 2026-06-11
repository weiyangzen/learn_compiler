# Research: sources/binutils-gdb/sim/ppc/hw_com.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_com.c`
- Purpose/integration: runtime model of a simple 16550-like serial device, exposing MMIO register behavior, stream-backed input/output, interrupt signaling, and instance I/O access.
- Important symbols/risks/study notes: `hw_com_device_init_data`, `read_com`, `write_com`, `update_com_interrupts`, and instance callbacks are the core paths; properties include `reg`/`alternate-reg`/`assigned-addresses`, `input-file`, `output-file`, buffering modes, and delays. Risks: FIFO behavior is intentionally simplified, input can block, EOF/carrier handling is approximate, and interrupt logic only models a small register/status subset.
