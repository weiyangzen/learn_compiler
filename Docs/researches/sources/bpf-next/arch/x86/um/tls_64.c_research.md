# Research: sources/bpf-next/arch/x86/um/tls_64.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/tls_64.c`
Purpose: minimal 64-bit TLS handling via FS base. Important symbols: `clear_flushed_tls()`, `arch_set_tls()`. Integration role: satisfies clone/settls semantics on x86_64 UML without descriptor juggling. Risks/study notes: GS base is not handled here; only `FS_BASE` is set from `CLONE_SETTLS`.
