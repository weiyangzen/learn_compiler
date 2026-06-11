# Research: sources/bpf-next/tools/power/cpupower/lib/cpufreq.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpufreq.c`
Purpose: major libcpupower implementation for cpufreq sysfs discovery and control.

Important symbols/configuration: layered helpers read/write under `/sys/devices/system/cpu/cpuX/cpufreq`; APIs cover current/hardware frequency, transition latency, EPP string, hardware limits, driver/governor/policy, available governors/frequencies/boost states, related/affected CPUs, stats, transition count, policy modification, and setting a fixed userspace frequency.

Dependencies: `cpufreq.h`, `cpupower_intern.h`, libc file/string APIs.

Integration role: primary userspace abstraction over the kernel cpufreq sysfs ABI, used both by the `cpupower` CLI and bindings.

Risks/study notes: many parsers return `0` on error and on legitimate zero values; linked-list builders manually parse space/newline-separated sysfs files and have repetitive error cleanup; governor validation is conservative and length-limited to 19 chars; `cpufreq_set_frequency()` switches to `userspace` governor opportunistically, which changes system policy as a side effect.
