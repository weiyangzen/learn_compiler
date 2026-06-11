# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/translation.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/translation.json`
Purpose: a Power8 PMU event table focused on translation behavior: DERAT/DTLB miss counts and page-table-entry reload source attribution. It is pure data: each object carries `EventCode`, `EventName`, `BriefDescription`, and sometimes `PublicDescription`.

Important symbols/configuration: page-size-specific miss events (`PM_DERAT_MISS_*`, `PM_DTLB_MISS_*`), aggregate miss events (`PM_DTLB_MISS`, `PM_TLB_MISS`, `PM_LSU_DERAT_MISS`), and reload-source breakdowns (`PM_DPTEG_FROM_L2`, `..._L3`, `..._LMEM`, `..._RL2L3_*`, `..._DL2L3_*`, `..._OFF_CHIP_CACHE`). Dependencies are mostly semantic: downstream tooling must map metric/event names to these exact strings and parse hex codes consistently.

Integration role: this file is the translation-focused event catalog for Power8 under `tools/perf/pmu-events`, likely paired with architecture-specific metric/event loaders. It complements later Power9 files by exposing the same kind of source-locality decomposition for TLB reloads.

Risks: `PublicDescription` is usually empty, so user-facing help will rely on terse `BriefDescription`; source names are similar enough to confuse remote/distant or cache/memory distinctions; page-size naming is architecture-sensitive and easy to misread during cross-generation comparisons.

Study notes: treat the file as a taxonomy of translation misses by page size and reload origin. The most useful clusters are aggregate miss counters versus locality/source counters, since metrics can combine them into rate and locality views.
