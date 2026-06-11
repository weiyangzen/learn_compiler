# Research: sources/bpf-next/arch/nios2/include/asm/ptrace.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/ptrace.h`
Purpose: kernel-side register-frame layout for traps/syscalls/context switches. Key structures are `struct pt_regs` and `struct switch_stack`, plus helpers `user_mode()`, `instruction_pointer()`, `current_pt_regs()`, and syscall-trace prototypes; it depends on UAPI ptrace definitions. Integration role: ABI shared by assembly entry code, ptrace, signals, and task creation; risk: field order is assembly-sensitive.
