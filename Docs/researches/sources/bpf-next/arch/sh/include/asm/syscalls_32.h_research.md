# Research: sources/bpf-next/arch/sh/include/asm/syscalls_32.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/syscalls_32.h`
- Purpose/key symbols: 32-bit SH syscall entry/exit helpers and special wrappers (`sys_sigreturn`, `sys_sh_pipe`, pread/pwrite wrappers, `sys_fadvise64_64_wrapper`, trace enter/leave, notify resume).
- Dependencies/integration/risks: Integrates syscall assembly entry code with C handlers that need SH-specific register reshuffling. Risk is wrapper ABI correctness, especially for 64-bit argument splitting.
