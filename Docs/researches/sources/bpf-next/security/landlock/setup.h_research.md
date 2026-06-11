# Research: sources/bpf-next/security/landlock/setup.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/setup.h`
Purpose: exports Landlock global setup state. Important symbols: `landlock_abi_version`, `landlock_initialized`, `landlock_errata`, `landlock_blob_sizes`, and `landlock_lsmid`. Dependencies: `linux/lsm_hooks.h`. Integration role: shared header for syscall entry points, hook registration, and blob offset consumers. Risks/study notes: mostly passive declarations; ABI version is defined in `syscalls.c`, not here.
