# Research: sources/bpf-next/arch/microblaze/include/asm/ptrace.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/ptrace.h`
Purpose: simple ptrace helper header over UAPI register layout. It defines `kernel_mode`, `user_mode`, IP/SP accessors, and `regs_return_value()` as `r3`. This is part of syscall/exception ABI interpretation.
