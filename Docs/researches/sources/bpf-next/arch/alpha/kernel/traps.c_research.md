# Research: sources/bpf-next/arch/alpha/kernel/traps.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/traps.c`
- Purpose: main Alpha trap/exception handling code for arithmetic faults, instruction faults, kernel/user unaligned accesses, debug entry, and PAL trap-vector setup.
- Important symbols/config: diagnostics via `dik_show_regs/code/trace`; `die_if_kernel()` taints and kills on kernel faults; `do_entArith`, `do_entIF`, `do_entDbg`, `do_entUna`, `do_entUnaUser` implement major trap classes; `trap_init()` registers PAL entrypoints with `wrent`.
- Dependencies/integration/risk: deeply tied to Alpha PAL/ISA details, exception tables, FPU emulation hooks, and signal delivery; risks are complexity of handwritten unaligned emulation, special-case WTINT/FEN handling, and fragile register-layout knowledge (`allregs`, `unauser_reg_offsets`) that must match entry stubs.
