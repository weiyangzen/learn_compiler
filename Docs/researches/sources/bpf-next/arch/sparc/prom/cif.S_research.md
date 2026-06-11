# Research: sources/bpf-next/arch/sparc/prom/cif.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/cif.S`
Purpose: assembler trampolines around IEEE-1275 client interface calls and callbacks. Important symbols: `prom_cif_direct` preserves selected globals around direct CIF invocation; `prom_cif_callback` transitions via `prom_world()`, reloads task/per-CPU context, invokes callback entry from caller-supplied vector, then restores PROM world. Dependencies/integration: used by `p1275.c`; relies on `p1275buf`, thread/per-CPU macros, and PROM world-switching conventions. Risks/study notes: callback path crosses firmware/kernel execution domains and preserves only specific globals, so calling convention assumptions are strict.
