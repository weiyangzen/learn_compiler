# Research: sources/bpf-next/arch/sparc/include/asm/winmacro.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/asm/winmacro.h`
Purpose: assembly macros for SPARC register window save/restore, trap-frame load/store, saved user-window handling, and current-task lookup. Important symbols: `STORE_WINDOW`, `LOAD_WINDOW`, `LOAD_PT_*`, `STORE_PT_*`, `SAVE_BOLIXED_USER_STACK`, and `LOAD_CURRENT`; dependencies are ptrace offset macros, `current_set`, and CPU-specific ASI/ASR access. Integration/risk/study: this is glue for trap/entry assembly, so offset correctness is critical; `LOAD_CURRENT` includes SMP patch-section machinery with platform-specific CPU-ID discovery.
