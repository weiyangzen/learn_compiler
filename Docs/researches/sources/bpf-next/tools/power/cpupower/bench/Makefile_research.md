# Research: sources/bpf-next/tools/power/cpupower/bench/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/Makefile`
Purpose: subordinate build file for the `cpufreq-bench` microbenchmark.

Important symbols/configuration: refuses standalone invocation; links either directly against `libcpupower` or static object files; injects `DEFAULT_CONFIG_FILE` path at compile time; installs executable, helper scripts, README, and sample config.

Dependencies: parent `cpupower` Makefile exports toolchain/config, plus libcpupower and `-lm`.

Integration role: optional benchmark component controlled by `CPUFREQ_BENCH`.

Risks/study notes: assumes parent make orchestrates `O=` output structure correctly; static mode duplicates core lib objects into the benchmark binary.
