# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/virtual-memory.json

Source group: `group-004473-4d642af773f7`
Grouped report: `Docs/researches/groups/group-004473-4d642af773f7_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/virtual-memory.json`
Purpose: core PMU event table for TLB and page-walk behavior on Broadwell-X. It covers DTLB/ITLB load and store miss paths, STLB hits, completed walks by page size, page-walk duration, EPT walk cycles, page-walker cache locality, and TLB flushes.

Important symbols/configuration: unlike the uncore files, these entries are core PMU-style and omit a `Unit` field. Common schema fields are `EventCode`, `UMask`, `Counter`, with notable additions:
`Errata` on many walk-related events (`BDM69`, sometimes `BDM98`),
`SampleAfterValue` hints for sampling defaults.
Major families:
`DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*` for misses, STLB hits, completed walks, and walk duration;
`EPT.WALK_CYCLES` for virtualization-related extended page table walks;
`PAGE_WALKER_LOADS.*` for where walker loads hit (`L1`, `L2`, `L3`, `MEMORY`);
`ITLB.ITLB_FLUSH` and `TLB_FLUSH.*` for flush activity.

Dependencies/integration role: this file feeds perf’s architectural event database for virtual-memory diagnostics. It integrates page-translation costs into perf’s event naming layer so users can profile address-translation pressure alongside cache and pipeline metrics.

Risks: the errata tags matter; many of the most interesting walk metrics are explicitly affected by documented hardware issues, so they should be treated cautiously in precise analysis. Several `PublicDescription` strings appear copy-adapted across load/store/ITLB variants, which can blur distinctions if consumed blindly. `SampleAfterValue` is guidance, not meaning; it should not be confused with event semantics.

Study notes: separate translation outcomes from translation cost. Use `*_MISS_CAUSES_A_WALK` and `STLB_HIT*` to understand miss resolution paths; use `*_WALK_COMPLETED*`, `*_WALK_DURATION`, and `PAGE_WALKER_LOADS.*` to study walk latency and cache residency. `EPT.WALK_CYCLES` is the virtualization-specific branch and should be analyzed independently from ordinary DTLB/ITLB misses.
