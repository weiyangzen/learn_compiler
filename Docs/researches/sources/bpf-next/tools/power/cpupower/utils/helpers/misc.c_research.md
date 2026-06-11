# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/misc.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/misc.c`
Collects mixed helpers: boost support detection, Intel turbo/perf-bias/EPP setters, AMD pstate mode, generic boost sysfs access, CPU online/offline set collection, and frequency formatting. Important functions are `cpufreq_has_x86_boost_support`, `cpupower_set_intel_turbo_boost`, `cpupower_intel_{get,set}_perf_bias`, `cpupower_set_epp`, `cpupower_amd_pstate_enabled`, `get_cpustate`, and `print_speed`. Dependencies are cpufreq sysfs paths, AMD PCI/MSR helpers, bitmask utilities, and `cpupower_intern.h` for raw sysfs read/write helpers. Integration role is as the glue layer beneath both top-level commands and monitors. Risks: `print_online_cpus`/`print_offline_cpus` allocate but never free their buffers, and many sysfs writes assume fixed-width short buffers.
