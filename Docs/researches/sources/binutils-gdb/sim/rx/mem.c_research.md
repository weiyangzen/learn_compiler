# Research: sources/binutils-gdb/sim/rx/mem.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/mem.c`
- Purpose: paged sparse memory system for RX with access accounting, content tagging, decode-cache invalidation, device hooks, and execution-error generation.
- Important symbols/config: two-level page tables `pt`/`ptr`/`ptdc`; `rx_mem_ptr`; content types (`MC_UNINIT`, `MC_DATA`, `MC_PUSHED_PC`); counters `mem_counters`; special MMIO handling for LEDs, SCI output, TPU counters; public typed accessors and stats APIs.
- Dependencies/integration: central dependency for loader, decoder, GDB adapter, tracing, and system-call/runtime logic; faults route through `execution_error`; big-endian code/data handling is coordinated with `rx_big_endian`.
- Risks/study notes: null-pointer dereference and unwritten-page/byte detection are explicit; writes invalidate per-address decode cache entries; reserved-address accesses call `generate_access_exception`; tracing nests via `tpr`; this file is a major correctness hotspot.
