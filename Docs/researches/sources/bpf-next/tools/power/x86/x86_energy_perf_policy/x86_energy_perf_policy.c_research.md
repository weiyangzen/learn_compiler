# Research: sources/bpf-next/tools/power/x86/x86_energy_perf_policy/x86_energy_perf_policy.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/power/x86/x86_energy_perf_policy/x86_energy_perf_policy.c`
This is a privileged MSR/sysfs control tool for Intel x86 power-policy tuning: EPB, HWP min/max/desired/window/EPP, turbo enable, package-level HWP, and platform-profile / SoC slider sysfs knobs. Key state is mostly global: CPU/package selection bitsets, feature flags from CPUID (`has_hwp`, `has_epb`, `has_hwp_request_pkg`), requested updates in `req_update`, and translation helpers for Broadwell-deep ratio/MSR encoding. It integrates with `/dev/cpu/*/msr` or Android-style `/dev/msr*`, `/proc/stat`, `/proc/cpuinfo`, topology sysfs, cpufreq sysfs, and platform-profile sysfs; command parsing supports both modern explicit flags and legacy EPB-only usage. Main risks are hardware-specific assumptions, destructive writes to MSRs, several global mutable flags driving control flow, package bitmasks limited to 64 packages, and subtle behavior differences when sysfs writes clip HWP limits before MSR updates.
