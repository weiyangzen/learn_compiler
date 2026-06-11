# Research: sources/bpf-next/arch/sh/kernel/perf_callchain.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/perf_callchain.c`
- Purpose: perf callchain collection for kernel samples; records `regs->pc` and then feeds reliable unwound addresses into `perf_callchain_store()`.
- Integration: thin wrapper around the active SH unwinder via `unwind_stack()`. Risk/study: unreliable frames are dropped entirely.
