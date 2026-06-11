# Research: sources/bpf-next/arch/riscv/include/asm/compat.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/compat.h`
Defines compat-task detection, `compat_user_regs_struct`, and conversion helpers between compat register layout and native `pt_regs`. Integration depends on thread flags (`TIF_32BIT`) and generic compat types; the ABI risk is that this struct and field ordering directly model user-visible 32-bit register state.
