# Research: sources/bpf-next/fs/proc/Kconfig

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/Kconfig`
- Purpose: Kconfig surface for procfs and key `/proc` subfeatures.
- Important symbols: `PROC_FS`, `PROC_KCORE`, `PROC_VMCORE`, `PROC_VMCORE_DEVICE_DUMP`, `PROC_SYSCTL`, `PROC_PAGE_MONITOR`, `PROC_CHILDREN`, `PROC_PID_ARCH_STATUS`, `PROC_CPU_RESCTRL`.
- Dependencies/config wiring: options gate procfs compilation and specific files under `/proc`; several select or depend on subsystem configs like `MMU`, `CRASH_DUMP`, `SYSCTL`, `VIRTIO_MEM`.
- Integration role: determines which procfs source files and runtime interfaces are compiled in; directly controls conditionals seen in the adjacent proc source.
- Risks: disabling options removes user-visible ABI files; enabling crash/core interfaces pulls in sensitive debug/export surfaces.
- Study notes: pair this with `fs/proc/Makefile` and with `#ifdef CONFIG_*` blocks in `base.c`/`array.c` to map Kconfig options to concrete proc entries.
