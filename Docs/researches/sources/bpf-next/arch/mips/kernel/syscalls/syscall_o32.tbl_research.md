# Research: sources/bpf-next/arch/mips/kernel/syscalls/syscall_o32.tbl

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/syscalls/syscall_o32.tbl`
- Purpose: authoritative syscall map for the o32 ABI, including legacy entry points, compat handlers, and architecture-specific slots.
- Important contents: five-column format with both native and compat entry points; includes classic o32-only calls (`syscall`, `sigreturn`, `socketcall`, old IPC numbering) plus newer time64 additions.
- Integration role: drives generated o32 syscall headers/tables and explains why many MIPS syscall handlers have o32-specific wrapper names like `sys32_sigreturn`, `sys_32_sigaction`, `sys_32_pread`, etc.
- Risks: this is the densest table, mixing obsolete placeholders, reserved numbers, compat fallbacks, and arch-specific IPC/syscall blocks at 393-402. It is easy to break ABI compatibility by renumbering or mislabeling compat entries.
- Study notes: if researching MIPS ABI history, this table is the most informative because it preserves old conventions alongside modern additions.
