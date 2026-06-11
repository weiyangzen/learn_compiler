# Research: sources/bpf-next/arch/mips/kernel/syscalls/syscall_n32.tbl

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/syscalls/syscall_n32.tbl`
- Purpose: authoritative syscall number map for the n32 ABI, including entry-point selection and compat redirection where needed.
- Important contents: five-column format `<nr> <abi> <name> <entry> <compat entry>`; mixes native handlers (`sys_*`, `__sys_*`) with many `compat_sys_*` shims for n32 structure/time layouts.
- Integration role: consumed by the syscall header/table generators; ties user-visible syscall numbers to symbols in core kernel and MIPS arch code such as `sysm_pipe`, `sysn32_rt_sigreturn`, `__sys_sysmips`, `sys_set_thread_area`.
- Risks: numbering includes reserved gaps and sync points with generic numbering; mistakes here would silently misbind ABI entry vectors. Time64 migrations are visible in high-number entries and older time32 handlers remain present.
- Study notes: n32 is “mixed width”: many syscalls use compat entry points even though this is not the o32 table.
