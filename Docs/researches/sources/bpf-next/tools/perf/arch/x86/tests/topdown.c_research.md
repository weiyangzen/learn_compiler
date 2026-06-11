# Research: sources/bpf-next/tools/perf/arch/x86/tests/topdown.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/topdown.c`
- Purpose: validates that parsed x86 topdown PMU events are tagged correctly as “slots” or “metrics” by perf’s architecture helpers.
- Important symbols: `event_cb()` parses each PMU event string into an `evlist`, then inspects each `evsel` using `arch_is_topdown_slots()` and `arch_is_topdown_metrics()`. `test__x86_topdown()` scans core PMUs and runs the callback for each event.
- Heuristics: the callback classifies event names by substring checks such as `"slots"`, `"topdown"`, and several known false-positive names (`uops_retired.slots`, `topdown.*_slots`, `slots_p`) that should not be treated as generic topdown slots/metrics.
- Dependencies: topdown utility helpers, PMU/event enumeration (`perf_pmu__for_each_event`, `perf_pmus__scan_core`), event parser, and `evlist`/`evsel` infrastructure.
- Integration role: protects perf’s event naming/metadata logic from regressions where parsed events would be grouped or treated as perf-metrics incorrectly.
- Risks: name-based matching is necessarily brittle; new PMU event names that contain `slots` or `topdown` may need explicit exceptions. The test only runs when `topdown_sys_has_perf_metrics()` reports support.
- Study notes: the file is about semantic labeling, not counter execution. The main value is the negative cases that guard against over-broad substring classification.
