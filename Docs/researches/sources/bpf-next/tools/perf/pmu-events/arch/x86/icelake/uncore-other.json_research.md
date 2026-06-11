# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/uncore-other.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/uncore-other.json`
- Purpose: package-level uncore clock source for Ice Lake.
- Important symbols: `UNC_CLOCK.SOCKET` on `Unit: "CLOCK"`, `Counter: "FIXED"`, `PerPkg: "1"`.
- Dependencies: `icl-metrics.json` uses it for `tma_info_system_socket_clks` and `UNCORE_FREQ`.
- Integration role: supplies the uncore timebase needed to turn package traffic or socket activity into frequency-style or rate-style metrics.
- Risks: this is package-scoped and fixed-function, so it should not be mixed with per-core clocks without explicit normalization.
- Study notes: although tiny, this file is structurally important because uncore metrics need a denominator distinct from `CPU_CLK_UNHALTED.*`.
