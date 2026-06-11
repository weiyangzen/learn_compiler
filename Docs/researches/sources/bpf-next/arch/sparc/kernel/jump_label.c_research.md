# Research: sources/bpf-next/arch/sparc/kernel/jump_label.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/jump_label.c`
Purpose: SPARC static-key text transformation backend. Important symbols: `arch_jump_label_transform()`, branch encodings for v8 `ba` and v9 `ba,pt %xcc`, `text_mutex`, `flushi()`. Dependencies: jump-label core, runtime text patching, architecture branch displacement limits. Integration role: rewrites a site between NOP and a direct branch to static-key target code. Risks/study notes: branch-offset ranges are enforced with `BUG_ON`; SPARC64 can use the shorter v9 branch only within a tighter window.
