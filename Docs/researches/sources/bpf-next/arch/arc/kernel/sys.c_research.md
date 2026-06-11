# Research: sources/bpf-next/arch/arc/kernel/sys.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/sys.c`
This file defines `sys_call_table` for ARC, wiring clone syscalls to assembly wrappers and `sys_mmap2` to `sys_mmap_pgoff`, then including the generated syscall table. It provides the low-level syscall dispatch table consumed from trap entry. Dependencies are `<asm/syscalls.h>` and `<asm/syscall_table_32.h>`. Risk is mainly ABI stability: syscall numbering and wrapper aliases must stay aligned with userspace headers and trap logic.
