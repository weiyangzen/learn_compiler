# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/other.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/other.json`
A very small raw-event file covering privilege-level cycles and split/UC lock duration. It exposes `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.

Important configuration points are `CounterMask` plus `EdgeDetect` on `RING0_TRANS`, which converts a cycle-style counter into transition counting, and the shared `EventCode 0x5C`/`0x63` split via `UMask`.

Integration role is narrow: these events provide low-level OS-vs-user and lock-path instrumentation that can be surfaced directly by `perf` or used by external analysis, but the visible metric file here does not heavily consume them.

Main risk is interpretive rather than syntactic: ring-cycle events are easy to misread as time ratios without proper normalization, and split-lock/UC-lock duration is highly workload- and platform-sensitive. Study notes: treat this as a supplemental file, not a core top-down dependency.
