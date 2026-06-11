# Research: sources/bpf-next/tools/power/cpupower/lib/cpupower.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpupower.h`
Purpose: public topology/CPU-online API header for libcpupower.

Important symbols/configuration: `struct cpupower_topology` and `struct cpuid_core_info` describe packages/cores and per-CPU placement; exports `get_cpu_topology()`, `cpu_topology_release()`, and `cpupower_is_cpu_online()`.

Dependencies: C/C++ linkage guards.

Integration role: lightweight external ABI for topology queries, used in the Python example and potentially CLI/reporting code.

Risks/study notes: `CPULIST_BUFFER` is defined here as 5, exposing a notable size constraint into the ABI struct layout.
