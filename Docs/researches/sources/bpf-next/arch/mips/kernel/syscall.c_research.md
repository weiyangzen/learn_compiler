# Research: sources/bpf-next/arch/mips/kernel/syscall.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/syscall.c`
- Purpose: MIPS-specific syscall helpers and wrappers, notably unusual `pipe`, MIPS `mmap` variants, thread-local storage setup, and `sysmips` operations.
- Important symbols: `sysm_pipe()`, `SYSCALL_DEFINE6(mips_mmap)`, `SYSCALL_DEFINE6(mips_mmap2)`, `SYSCALL_DEFINE1(set_thread_area)`, `mips_atomic_set()`, `SYSCALL_DEFINE3(sysmips)`, and `SYSCALL_DEFINE3(cachectl)`.
- ABI/ISA details: `pipe` returns fds in registers `$v0/$v1`; `mips_mmap{,2}` validate page alignment differently; `mips_atomic_set()` contains LL/SC inline assembly, WAR-specific variants, and a software fallback using global `ll_bit/ll_task`.
- Dependencies/integration: tied to syscall exit conventions (`syscall_exit` jump), CP0 userlocal support, `current_pt_regs()`, thread flags for `MIPS_FIXADE`, and syscall table entries generated from the `.tbl` files.
- Risks: `mips_atomic_set()` bypasses normal C return flow and manually edits syscall result registers; user address alignment/access checks are narrow; software LL/SC emulation depends on scheduler clearing `ll_bit`.
- Study notes: this file explains several non-generic syscall table entries in the MIPS syscall manifests, especially `sysm_pipe`, `sys_mips_mmap`, `__sys_sysmips`, and `sys_set_thread_area`.
