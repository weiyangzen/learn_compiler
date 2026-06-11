# Research: sources/bpf-next/arch/arc/include/asm/syscalls.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/syscalls.h`
Declares ARC-specific syscall wrappers such as `sys_clone_wrapper`, `sys_cacheflush`, TLS syscalls, and `sys_arc_usr_cmpxchg`. Risk: the `sys_cacheflush` prototype appears malformed (`uint32_t, uint32_t uint32_t`) and likely would not compile as shown; that is the standout issue in this file.
