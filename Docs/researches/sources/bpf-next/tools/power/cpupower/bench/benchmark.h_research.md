# Research: sources/bpf-next/tools/power/cpupower/bench/benchmark.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/benchmark.h`
Purpose: benchmark interface plus the synthetic CPU-load macro.

Important symbols/configuration: `ROUNDS(x)` performs a heavy floating-point/transcendental loop using `pow`, `sqrt`, and `atan2`; `start_benchmark()` is the public entry.

Dependencies: math library at link time.

Integration role: shared contract between the benchmark engine and its callers.

Risks/study notes: macro-based workload has side-effect-free-looking casts solely to burn CPU; numerical choices are arbitrary and architecture/libm dependent, so calibration portability matters.
