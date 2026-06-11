# Research: sources/bpf-next/arch/x86/include/asm/user32.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/user32.h`
Purpose: IA32-compatible ptrace/core-dump data structures, likely for compat handling on x86 systems that need 32-bit user ABI representations.

Important symbols/configuration: defines `user_i387_ia32_struct`, `user32_fxsr_struct`, `user_regs_struct32`, and top-level `struct user32`. Field widths are explicitly `u32`/`int`/`unsigned short` shaped for 32-bit external layout.

Dependencies/integration: this is pure data-layout definition, consumed by ptrace/core-dump compat code.

Risks/study notes: structure packing and exact field order are ABI-critical. There are naming/layout differences versus `user_32.h`, so study which paths use `user32.h` versus the native 32-bit `struct user`.
