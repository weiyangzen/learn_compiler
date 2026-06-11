# Research: sources/bpf-next/arch/powerpc/perf/power10-events-list.h

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/power10-events-list.h`
- Purpose: declarative list of selected POWER10 event codes used by `power10-pmu.c`.
- Important symbols/config: `EVENT(name, code)` invocations define generic/core/cache/TLB/branch events and special `MEM_LOADS` / `MEM_STORES` encodings with marked-sampling threshold fields baked in.
- Dependencies: included by `power10-pmu.c` after redefining `EVENT`.
- Integration role: centralizes numeric raw event values used for generic perf aliases and cache-event tables.
- Risks: comments indicate some events are carefully finish-gated or load/store-mode-specific; misuse outside the intended PMU format would be easy.
- Study notes: `PM_CYC_ALT` and `PM_INST_CMPL_ALT` exist specifically to seed alternative-event handling.
