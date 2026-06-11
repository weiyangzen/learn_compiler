# Research: sources/bpf-next/arch/sparc/power/hibernate.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/power/hibernate.c`
Purpose: sparc64 hibernation support glue in C. Important symbols: global `saved_context`, `pfn_is_nosave()`, `save_processor_state()`, `restore_processor_state()`. Dependencies/integration: uses linker-defined `__nosave_*`, VIS/FPU save helper `save_and_clear_fpu()`, and TSB context reload `tsb_context_switch_ctx()`. Risks/study notes: restore path assumes `current->active_mm` and its context remain meaningful after resume trampoline completes.
