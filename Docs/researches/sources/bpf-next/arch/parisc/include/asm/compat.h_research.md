# Research: sources/bpf-next/arch/parisc/include/asm/compat.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/compat.h`
Defines 32-bit compat ABI types and layouts for parisc, including `compat_stat`, `compat_sigcontext`, and SysV IPC structs, plus `is_compat_task()`. This header is ABI-critical for 32-bit userspace on 64-bit kernels; packed sizes and field widths are the main study area.
