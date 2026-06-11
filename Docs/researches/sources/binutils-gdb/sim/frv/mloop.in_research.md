# Research: sources/binutils-gdb/sim/frv/mloop.in

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/mloop.in`
Shell-template source for generating the FR-V simulator main execution loop. It emits helper code for instruction extraction, execution, parallel write queue init/writeback, cache prefetch simulation, and the full VLIW step loop used by generated `mloop.c`.

Important flow is: `extract()` decodes and fills `ARGBUF`; `execute()` runs semantic functions and invokes profiling/model passes; `@cpu@_parallel_write_init()` resets write queue state and interrupt-side accumulators; `@cpu@_parallel_write_queued()` replays queued writes in instruction context, suppressing some writes after imprecise exceptions unless forced, and applies delayed LR updates; the full-exec template resets VLIW grouping, simulates instruction prefetch, scache-looks up instructions, enforces VLIW constraints/interrupt checks, executes up to `FRV_VLIW_SIZE`, then calls `frv_process_interrupts`.

Dependencies are on generated decode/semantic functions, scache, CGEN write queue execution, profiling/model callbacks, VLIW helpers, interrupt state, and cache/prefetch structures. Integration role is decisive: this template defines execution ordering, especially the relationship between decode, slot assignment, queued side effects, writeback, branch resolution, profiling passes, and interrupt handling. Risks are around ordering assumptions: GR0 is forcibly zeroed before each insn, only the first queued branch writes PC, imprecise exception suppression is write-kind-sensitive, and timer support temporarily forces model profiling on. Study note: if behavior seems surprising, inspect this loop before individual instruction semantics because many architectural effects happen here rather than inside semantic functions.
