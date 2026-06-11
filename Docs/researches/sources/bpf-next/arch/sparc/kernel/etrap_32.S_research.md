# Research: sources/bpf-next/arch/sparc/kernel/etrap_32.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/etrap_32.S`
Purpose: SPARC32 trap-entry setup that builds `pt_regs`, switches stacks, and handles register-window spill cases. Important symbols: `trap_setup`, `trap_setup_from_user`, `trap_setup_kernel_spill`, `trap_setup_user_spill`, `TI_UWINMASK`, `STORE_PT_ALL`, patch points `tsetup_patch*` and `tsetup_7win_patch*`. Dependencies: window-management macros, `thread_info` layout, MMU-specific stack validation, runtime boot patching for 7-window CPUs. Integration role: every trap path that needs a full frame comes here before C-level handling. Risks/study notes: user-window spill handling and bad-stack detection are subtle; many instructions are runtime-patched based on window count, so static reading must account for those substitutions.
