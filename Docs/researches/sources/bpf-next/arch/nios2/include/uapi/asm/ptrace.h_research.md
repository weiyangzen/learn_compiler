# Research: sources/bpf-next/arch/nios2/include/uapi/asm/ptrace.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/uapi/asm/ptrace.h`
Purpose: userspace ptrace register numbering ABI. It defines `PTR_*` indices for 49 GPR/control registers and `struct user_pt_regs { __u32 regs[49]; }`. Integration role: must stay consistent with KGDB, ELF regsets, and kernel `ptrace.c`.
