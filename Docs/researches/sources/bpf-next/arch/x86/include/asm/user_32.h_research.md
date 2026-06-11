# Research: sources/bpf-next/arch/x86/include/asm/user_32.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/user_32.h`
Purpose: native 32-bit `struct user` / FPU / register layouts used for ptrace and traditional core dumps.

Important symbols/configuration: defines `user_i387_struct`, `user_fxsr_struct`, `user_regs_struct`, and `struct user`. Extensive comments explain the historical core-file layout assumptions used by gdb and the meaning of the dumped segments.

Dependencies/integration: included through `asm/user.h` on `CONFIG_X86_32`. This is exported-format data, not kernel-internal execution logic.

Risks/study notes: comments make clear this is a legacy/stable external contract. `struct user_regs_struct` intentionally matches the old user-mode `pt_regs` layout rather than current internal kernel register layouts.
