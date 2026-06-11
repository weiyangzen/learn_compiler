# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/uncore-other.json

Source group: `group-004515-fda8596730cb`
Grouped report: `Docs/researches/groups/group-004515-fda8596730cb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/uncore-other.json`
Purpose: minimal uncore table defining the socket clock event.

Important symbols/configuration:
- Single fixed event: `UNC_CLOCK.SOCKET`, `Counter: FIXED`, `EventCode: 0xff`, `PerPkg: 1`, `Unit: "CLOCK"`.

Dependencies/integration role:
- `rkl-metrics.json` uses it as `tma_info_system_socket_clks` and from there derives `UNCORE_FREQ`.
- This is a foundational timing denominator for package-level frequency-style metrics.

Risks:
- Because it is package-scoped and fixed, it should not be mixed mentally with per-thread core clocks.
- Any metric built on it inherits whatever sampling/scheduling support perf has for this specific uncore block.

Study notes:
- This file is tiny but important: it provides the only visible direct uncore clock source in the subset.
