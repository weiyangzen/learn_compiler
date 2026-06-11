# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-other.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-other.json`

- Purpose: defines the Tiger Lake package clock source used by uncore/system metrics.
- Important symbols/configuration:
  - Single event: `UNC_CLOCK.SOCKET`.
  - `Counter: "FIXED"` and `Unit: "CLOCK"` distinguish it from programmable ARB/IMC counters.
  - `PerPkg: "1"` makes it a package-scope timebase.
- Dependencies/integration:
  - `tgl-metrics.json` uses `UNC_CLOCK.SOCKET` as `tma_info_system_socket_clks`, and `UNCORE_FREQ` divides it by dies and time.
- Risks:
  - Because it is a fixed counter, collection assumptions differ from generic event programming.
  - Mixing this package clock with per-thread/per-core numerators can produce misleading ratios if scope is ignored.
- Study notes:
  - This file is tiny but functionally important: many derived SoC metrics need a stable uncore clock denominator.
