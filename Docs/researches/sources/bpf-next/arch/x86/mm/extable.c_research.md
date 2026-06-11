# Research: sources/bpf-next/arch/x86/mm/extable.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/extable.c`
Purpose: x86 exception-table fixup dispatcher for faults in special instruction sequences. Important symbols: `fixup_exception()`, many `ex_handler_*` helpers (`default`, `zeropad`, `fault`, `sgx`, `fprestore`, `uaccess`, `msr`, `imm_reg`, `ucopy_len`, `eretu`), and `ex_get_fixup_type()`. Dependencies/integration: depends on decoded extable metadata bits, pt_regs access helpers, SGX/FRED/MSR/FPU infrastructure, and early boot fixup via `early_fixup_exception()`. Risks: this is central fault-recovery control flow; each handler mutates regs in architecture-specific ways, so wrong fixup metadata or handler selection can silently convert real faults into continued execution with corrupted state.
