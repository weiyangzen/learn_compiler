# Research: sources/bpf-next/arch/sparc/power/hibernate_asm.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/power/hibernate_asm.S`
Purpose: low-level suspend/resume trampoline for sparc64 hibernation. Important symbols: `swsusp_arch_suspend` saves register-window/state/global registers into `saved_context` then calls `swsusp_save`; `swsusp_arch_resume` flushes TLBs, copies pages from restore PBE list in physical-bypass mode, restores privileged register state, and returns with interrupts re-enabled. Dependencies/integration: uses offsets from `asm-offsets.h`, global `restore_pblist`, `saved_context`, and `__flush_tlb_all`. Risks/study notes: resume runs with MMU-bypass ASI and manually reconstructs CPU privileged state; ordering is critical and only a narrow register set is preserved in C-visible storage.
