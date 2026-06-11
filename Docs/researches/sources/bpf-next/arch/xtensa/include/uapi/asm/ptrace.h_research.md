# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/ptrace.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/ptrace.h`
Purpose: Xtensa ptrace UAPI register numbering and `user_pt_regs` layout. Integration role: strace/gdb/ptrace tooling ABI. Risks/study notes: register numbers and struct layout must match kernel regset/ptrace implementation exactly.
