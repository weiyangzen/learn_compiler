# Research: sources/bpf-next/tools/perf/arch/x86/util/intel-bts.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/intel-bts.c`
- Purpose: wires Intel BTS into perf’s `auxtrace_record` interface for recording, metadata emission, snapshot handling, and teardown.
- Important symbols/configuration: `intel_bts_recording`, `intel_bts_info_fill()`, `intel_bts_recording_options()`, snapshot helpers (`intel_bts_parse_snapshot_options()`, `intel_bts_find_snapshot()`), and `intel_bts_recording_init()` which installs callbacks and sets branch-packet alignment.
- Dependencies/integration/risks: depends on perf PMU discovery, `evlist`/`evsel` ordering, TSC conversion, and AUX mmap sizing rules; notable risk is snapshot wrap detection being heuristic (`intel_bts_first_wrap()` scans buffer tail for nonzero data), plus `intel_bts_alloc_snapshot_refs()` overwrites the old pointer after `calloc()+memcpy()` without freeing the prior array.
