# Research: sources/binutils-gdb/sim/ppc/hw_pal.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/hw_pal.c`
- Purpose: small “glue logic” device exposing firmware-oriented simulator controls: reset, CPU ID/count, synthetic interrupt injection, and console FIFO/status registers.
- Important symbols: register offsets in the `hw_pal_*` enum; `hw_pal_device` holds one-byte input/output buffers plus an attached `disk` pointer; `scan_hw_pal` and `write_hw_pal` bridge to host stdio.
- Dependencies: uses `device_table.h`, `cpu.h`, and simulator I/O helpers like `sim_io_read_stdin`, `sim_io_write_stdout`, `cpu_halt`, `device_interrupt_event`.
- Integration role: device-tree MMIO endpoint and also a `device_instance` implementation for stream-style access; interrupt output ports are `"int"` for up to `MAX_NR_PROCESSORS`.
- Risks/study notes: MMIO accesses ignore most width/alignment rules described in the header comment and mostly operate on `unsigned_1`; interrupt writes treat `byte[0]` as port and `byte[1]` as level, so endianness/width assumptions matter; `disk` is stored on attach but unused in this file.
