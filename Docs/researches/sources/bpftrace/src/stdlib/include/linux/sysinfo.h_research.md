# Research: sources/bpftrace/src/stdlib/include/linux/sysinfo.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/sysinfo.h`
Purpose: vendored Linux UAPI definition of `struct sysinfo`. Important symbols: `SI_LOAD_SHIFT` and the struct fields describing uptime, load, RAM/swap, process count, and padding. Dependencies: `<linux/types.h>` for kernel-sized integer aliases. Integration role: enables code using the `sysinfo` ABI shape during stdlib compilation. Risks/study notes: field widths and padding are ABI-critical, especially the trailing `_f[...]` padding sized from kernel word width.
