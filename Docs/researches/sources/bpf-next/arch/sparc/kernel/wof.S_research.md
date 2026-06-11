# Research: sources/bpf-next/arch/sparc/kernel/wof.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/wof.S`
- Purpose: SPARC32 window overflow trap handler, deciding whether to spill to user stack, kernel stack, or per-thread overflow buffers.
- Important symbols/config: `spill_window_entry`, patched `spnwin_patch*` sites for 7-window CPUs, `TI_UWINMASK`, `TI_W_SAVED`, buffered-window save logic, and `spwin_srmmu_stackchk`.
- Dependencies/integration: depends on trap-entry register conventions, MMU no-fault probing via SRMMU control registers, and C fallback `window_overflow_fault`.
- Risks/study notes: this is extremely stateful trap code with trap globals, live WIM rotation, and mixed user/kernel paths. The no-fault MMU probe trick is a central mechanism and a major audit point.
