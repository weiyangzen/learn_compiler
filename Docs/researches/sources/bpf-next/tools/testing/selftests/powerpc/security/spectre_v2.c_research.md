# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/spectre_v2.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/spectre_v2.c`
Purpose: correlates reported Spectre v2 mitigation state from sysfs with measured branch misprediction rates. Important symbols: `enum spectre_v2_state`, `get_sysfs_state()`, PMU event configs `PM_BR_*`, `do_count_loop()`, and assembly helpers `pattern_cache_loop()`/`indirect_branch_loop()`. Dependencies: `../pmu/event.h`, `prctl(PR_TASK_PERF_EVENTS_*)`, Power8+/Power9 PMU events, and sysfs vulnerability strings. Integration role: cross-checks policy reporting against actual predictor behavior in userspace. Risks/study notes: the sysfs string parser is order-sensitive; thresholds (15%, 25%, 95%) are heuristic and architecture-specific, though the code explicitly treats some extreme mismatches as safe-to-skip rather than hard failures.
