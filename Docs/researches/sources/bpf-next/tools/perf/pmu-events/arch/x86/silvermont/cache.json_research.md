# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/cache.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/cache.json`
- Purpose: Silvermont core cache/memory-response event table, including generic cache events, retired memory uops, RehabQ/store-forwarding diagnostics, and extensive offcore-response encodings.
- Important symbols/configuration: core cache pressure is exposed through `CORE_REJECT_L2Q`, `L2_REJECT_XQ`, `LONGEST_LAT_CACHE.*`; retired memory ops via `MEM_UOPS_RETIRED.*`; offcore filters use `OFFCORE_RESPONSE` with mandatory `MSRIndex`/`MSRValue`; replay/reissue behavior is tracked by `REHABQ.*`. Some events are PEBS-capable.
- Dependencies: strongly depends on perf supporting model-specific offcore programming via paired MSRs (`0x1a6,0x1a7`) plus event `0xB7`; also depends on PEBS support for marked events.
- Integration role: this is the richest Silvermont data-source file for cache hierarchy and external response attribution, letting perf map high-level cache misses to concrete snoop/offcore response classes.
- Risks: offcore-response correctness is fragile because semantics are split across `EventCode`, `UMask`, and `MSRValue`; any typo silently changes the monitored transaction set. The file also mixes generic aliases and highly specific derived aliases, so duplication must stay consistent.
- Study notes: treat `OFFCORE_RESPONSE.*.OUTSTANDING` as occupancy-style events and `*.ANY_RESPONSE`/`*.L2_MISS.*` as transaction counts; `MEM_UOPS_RETIRED.*` and `REHABQ.*` are useful cross-checks for load/store pathologies that do not require offcore MSR programming.
