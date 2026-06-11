# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/helpers.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/helpers.h`
Central shared header for cpupower utilities. It defines i18n macros, debug-print behavior, exported global state, CPU capability flags, the `cpupower_cpu_info` struct, x86-only helper declarations, and generic CPU-state utilities like `print_speed`. Dependencies include `libintl`, `locale`, local bitmask, and `<cpupower.h>`. Integration role is as the common cross-module contract tying CLI, sysfs, MSR, PCI, and monitor code together. Risks: global-state exposure makes ownership diffuse, and there is an unconditional `extern int be_verbose;` even when debug is compiled out.
