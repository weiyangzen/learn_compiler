# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/msr.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/msr.c`
Minimal x86 MSR access helper. It exposes `read_msr`, `write_msr`, and `msr_intel_get_turbo_ratio`, all by reading `/dev/cpu/<n>/msr`. Dependencies are the kernel `msr` driver and capability gating from `cpupower_cpu_info`. Integration role is foundational for Intel and AMD monitor/boost/perf-bias features. Risks: uses `lseek(..., SEEK_CUR)` instead of absolute `SEEK_SET`, which works only because the file offset starts at 0 after open; errors are collapsed to `-1` without preserving detailed `errno`.
