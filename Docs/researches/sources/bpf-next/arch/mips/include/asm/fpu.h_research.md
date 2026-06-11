# Research: sources/bpf-next/arch/mips/include/asm/fpu.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/fpu.h`
- Purpose: main kernel FPU ownership, enable/disable, mode-selection, context save/restore, and lazy-state management API.
- Important symbols/config: `enum fpu_mode`, `__enable_fpu`, `__disable_fpu`, owner checks, `own_fpu*`, `lose_fpu*`, `init_fp_ctx`, `save_fp/restore_fp/get_fpu_regs`; extensive `CONFIG_MIPS_FP_SUPPORT` stubs when disabled.
- Dependencies/integration/risk: depends on CP0 status/config5 bits, hazards, CPU feature macros, thread flags, MSA state, and task thread layout. High-risk code: lazy ownership, FR/FRE mode transitions, NaN mode validation, and interaction with MSA state all need exact sequencing.
