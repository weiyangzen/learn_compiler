# Research: sources/bpf-next/tools/power/cpupower/utils/cpufreq-info.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpufreq-info.c`
Implements `cpupower frequency-info`, combining sysfs/libcpufreq queries with x86-specific boost/MSR reporting. Important symbols are option handlers like `get_boost_mode`, `get_freq_kernel`, `get_latency`, `debug_output_one`, plus global formatting flags `human` and `no_rounding`. It depends on `cpufreq.h`, `helpers/sysfs.h`, `helpers/helpers.h`, `helpers/bitmask.h`, and architecture helpers such as `decode_pstates`, `msr_intel_get_turbo_ratio`, and `amd_pstate_show_perf_and_freq`. Integration role is a read-only diagnostic frontend over cpufreq, cpu vendor capability detection, and CPU selection masks. Risks: several linked-list walkers advance to the tail then free only the tail pointer, and `get_latency()` appears to invert the `get_epp()` check, so EPP support may incorrectly force an error path.
