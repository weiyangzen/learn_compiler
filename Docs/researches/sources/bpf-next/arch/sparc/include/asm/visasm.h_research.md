# Research: sources/bpf-next/arch/sparc/include/asm/visasm.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/asm/visasm.h`
Purpose: assembly/C helpers for entering VIS code while safely managing FPU state on SPARC64. Important symbols: `VISEntry`, `VISExit`, half/fast variants, `save_and_clear_fpu()`, and `vis_emul()`; dependencies are `asm/pstate.h`, `asm/ptrace.h`, and an external `VISenter` routine. Integration/risk/study: these macros are used by low-level VIS paths and depend on exact register clobber/preservation rules, especially `%o5` in the half-fast path; study `FPRS_FEF`/`FPRS_DU` handling first.
