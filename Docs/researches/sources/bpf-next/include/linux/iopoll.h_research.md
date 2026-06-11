# Research: sources/bpf-next/include/linux/iopoll.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iopoll.h`
- Purpose: polling macros for MMIO or arbitrary condition checking with timeout, in sleepable and atomic variants.
- Important symbols/config: `poll_timeout_us` and `poll_timeout_us_atomic` are the generic engines; `read_poll_timeout*` and typed wrappers `readl_poll_timeout`, `readq_relaxed_poll_timeout_atomic`, etc. specialize them for register accessors.
- Dependencies/integration/risks/study notes: depends on timekeeping/delay/io primitives. Integration role is driver wait loops around hardware state changes. Risks: the macros reevaluate `op`/`cond`; sleepable variants cannot run in atomic context; atomic variants intentionally approximate wall-clock time and may underestimate it.
