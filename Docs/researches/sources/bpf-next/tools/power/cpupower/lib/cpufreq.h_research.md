# Research: sources/bpf-next/tools/power/cpupower/lib/cpufreq.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpufreq.h`
Purpose: public libcpufreq/libcpupower header for cpufreq operations and data structures.

Important symbols/configuration: defines `cpufreq_policy`, linked-list structs for governors/frequencies/CPU sets/stats, and the full read/write API surface.

Dependencies: usable from C and C++ via `extern "C"` guards.

Integration role: external ABI for cpufreq-related libcpupower consumers, including the main CLI and bindings.

Risks/study notes: ownership rules are manual and scattered (`put_*` functions must be paired correctly); several APIs return `0`/`NULL` on failure rather than detailed errors.
