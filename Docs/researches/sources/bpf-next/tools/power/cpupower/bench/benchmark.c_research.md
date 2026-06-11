# Research: sources/bpf-next/tools/power/cpupower/bench/benchmark.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/benchmark.c`
Purpose: benchmark engine comparing load timing under `performance` versus a configurable governor.

Important symbols/configuration: `calculate_timespace()` calibrates how many `ROUNDS()` iterations roughly match a target load time; `start_benchmark()` loops through rounds/cycles, switches governors, performs sleep+load cycles, logs average times, and reports performance ratio.

Dependencies: `config.h`, `system.h`, `benchmark.h`, math-based `ROUNDS()` macro, and libcpupower governor-changing helpers.

Integration role: core measurement workload used by `cpufreq-bench`.

Risks/study notes: calibration is heuristic and repeated only four times; timing subtracts sleep duration but not other overhead; governor switches happen synchronously and may fail or have settling delays that skew results.
