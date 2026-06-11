# Research: sources/bpf-next/tools/perf/bench/pmu-scan.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/pmu-scan.c`
- Purpose: benchmarks `perf_pmus__scan*()` sysfs PMU discovery paths and validates scan stability across repeated runs.
- Important symbols: `iterations` CLI knob; `struct pmu_scan_result` caches baseline PMU metadata; `save_result()` snapshots initial PMU state; `check_result()` compares later scans against the snapshot; `run_pmu_scan()` times both `perf_pmus__scan_core(NULL)` and full `perf_pmus__scan(NULL)`.
- Dependencies: perf PMU model/types from `util/pmu.h` and `util/pmus.h`, list traversal via `list_for_each`, statistics helpers from `util/stat.h`, parse-options framework.
- Integration role: registered by `builtin-bench.c` under `perf bench internals pmu-scan`; exercises perf’s PMU enumeration code rather than kernel PMU behavior directly.
- Risks: `stats` is initialized once before both benchmark phases, so the second phase reuses first-phase samples and its reported average/stddev is aggregated rather than isolated; `save_result()` assumes PMU topology is stable across the run; failures destroy current PMU cache aggressively via `perf_pmus__destroy()`.
- Study notes: useful as a map of the perf PMU cache lifecycle: scan, inspect aliases/formats/caps, then destroy and rebuild.
