# Research: sources/bpf-next/arch/x86/um/ptrace.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/ptrace.c`
Purpose: defines UML user-regset view and shared general/FP/XSTATE regset get/set operations; also handles 32-bit i387<->fxsave conversions. Important symbols: `twd_i387_to_fxsr()`, `twd_fxsr_to_i387()`, `genregs_get/set()`, `generic_fpregs_get/set()`, `uml_regsets[]`, `task_user_regset_view()`, `init_regset_xstate_info()`. Dependencies: `host_fp_size`, `getreg()/putreg()`, regset APIs, bitness-specific FP structures. Integration role: central ptrace/core-dump register export layer. Risks/study notes: legacy FP regset is only for 32-bit compatibility and signal frames; XSTATE regset length is patched at init from host capabilities.
