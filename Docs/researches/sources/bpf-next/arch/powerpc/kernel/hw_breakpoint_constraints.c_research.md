# Research: sources/bpf-next/arch/powerpc/kernel/hw_breakpoint_constraints.c

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/hw_breakpoint_constraints.c`
Purpose: constraint checking used by the breakpoint exception path to decide whether a DABR/DAWR hit is real, extraneous, or invalid. Important symbols are `wp_check_constraints()` and `wp_get_instr_detail()`, backed by helpers for user-range vs hardware-aligned-range overlap and `check_dawrx_constraints()` privilege/type filtering; logic changes for `CPU_FTR_ARCH_31`, `CONFIG_PPC_8xx`, cache operations, and VSX/VMX alignment. Integration is tightly coupled to `hw_breakpoint.c` and instruction analysis in `asm/sstep.h`; main risk is subtle address-range math, especially DAWR hardware alignment and the distinction between true match and `HW_BRK_TYPE_EXTRANEOUS_IRQ`.
