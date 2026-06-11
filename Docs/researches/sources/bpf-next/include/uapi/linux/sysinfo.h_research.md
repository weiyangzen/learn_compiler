# Research: sources/bpf-next/include/uapi/linux/sysinfo.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sysinfo.h`
Purpose: ABI for the `sysinfo` syscall result. Important symbols: `SI_LOAD_SHIFT` and `struct sysinfo` with uptime, load averages, RAM/swap counts, process count, highmem stats, `mem_unit`, and trailing padding; depends on `<linux/types.h>`. Integration role: coarse system-memory/load snapshot for libc and system tools. Risks/study: field widths are architecture types, `_f` padding is legacy-libc driven, and values may need scaling by `mem_unit`.
