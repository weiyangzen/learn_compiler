# Research: sources/bpf-next/tools/testing/selftests/x86/srso.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/srso.c`
Purpose: simple perf-based check for AMD Zen1-4 SRSO Safe-RET mitigation by comparing retired RETs and retired mispredicted RETs. Important symbols/config: raw perf events `0xc8` and `0xc9`, `__cpuid(1, ...)` family gating, `perf_event_open`, `PERF_EVENT_IOC_{RESET,ENABLE,DISABLE}`. Dependencies/integration: requires perf subsystem access and AMD Zen-family PMU encoding; excludes user and hypervisor counts to focus on kernel activity during a 10-second sleep. Risks/study notes: result is heuristic (“almost equal” counts) rather than pass/fail; PMU event meanings and CPUID family filter are the critical assumptions.
