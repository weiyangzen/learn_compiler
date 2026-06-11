# Research: sources/bpf-next/arch/sh/include/uapi/asm/stat.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/uapi/asm/stat.h`
SH `stat`/`stat64` UAPI layouts, including `__old_kernel_stat` and the padded `stat64` shape compatible with old glibc. This is heavily ABI-constrained; the `STAT64_HAS_BROKEN_ST_INO` marker is a clue that historical compatibility drove the odd padding.
