# Research: sources/bpf-next/tools/power/cpupower/lib/cpuidle.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpuidle.c`
Purpose: libcpupower implementation for cpuidle state and cpuidle-global sysfs access.

Important symbols/configuration: per-state helpers read/write under `cpuX/cpuidle/stateY`; public APIs expose state count, name/desc, latency/residency/usage/time, enable/disable support, and global governor/driver strings; disable support is feature-detected by the presence of the `disable` file.

Dependencies: `cpuidle.h` and `cpupower_intern.h`.

Integration role: cpuidle-facing half of libcpupower, used by CLI and Python bindings.

Risks/study notes: return conventions are mixed (`0`, negative sentinel codes, or empty pointers); `cpuidle_state_count()` walks `stateN` directories iteratively and assumes contiguous numbering; global governor accessor prefers `current_governor_ro` over writable `current_governor`.
