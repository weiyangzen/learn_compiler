# Research: sources/bpf-next/include/trace/events/cma.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/cma.h`
- Purpose: tracepoints for CMA allocation lifecycle: release, allocation start, allocation finish, and busy-retry.
- Important symbols/configuration: all events key on CMA region `name`, PFN/page, allocation count, and alignment; `cma_alloc_start` additionally logs requested, available, and total counts.
- Dependencies: `linux/types.h`, `linux/tracepoint.h`.
- Integration role: gives a lightweight view into contiguous-memory pressure and allocation outcomes for CMA users.
- Risks: events expose both PFN and `struct page *`; pointer values are useful for correlation but not stable identities across runs. No enum/string conversion is needed, so traces are straightforward numeric state dumps.
- Study notes: this file is a minimal subsystem-specific tracing surface with no event classes, useful as a contrast to larger trace headers.
