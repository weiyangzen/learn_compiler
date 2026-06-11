# Research: sources/bpf-next/arch/s390/kernel/syscalls/syscall.tbl

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/syscalls/syscall.tbl`
- Canonical s390 syscall-number table; defines syscall number, ABI (`common` only here), public name, and kernel entry symbol.
- Includes s390-specific entries such as `s390_ipc`, `s390_personality`, `s390_runtime_instr`, `s390_guarded_storage`, `s390_sthyi`, and PCI MMIO helpers, alongside generic Linux syscalls.
- `sys_ni_syscall` placeholders preserve numbering for removed/unsupported legacy interfaces.
- Integration role: source for generated `unistd_64.h` and `syscall_table.h`; effectively the syscall ABI contract for s390 userspace.
- Risks/study notes: numbering stability matters; adding or repurposing entries is ABI-sensitive. Study alongside `syscall.c` and the generator Makefile.
