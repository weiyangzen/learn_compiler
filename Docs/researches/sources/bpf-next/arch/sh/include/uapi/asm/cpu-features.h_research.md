# Research: sources/bpf-next/arch/sh/include/uapi/asm/cpu-features.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/uapi/asm/cpu-features.h`
Bitmask definitions for SH CPU capabilities exposed via `AT_HWCAP`. The comment explicitly ties it to `cpu_flags[]` in `arch/sh/kernel/setup.c`; changing or reordering flags requires synchronized kernel/userland reporting.
