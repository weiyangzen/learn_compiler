# Research: sources/bpf-next/arch/mips/fw/arc/identify.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/identify.c`
Purpose: identifies ARC machines from the root firmware component and sets Linux-visible system type and PROM flags. Key symbols: `struct smatch`, `mach_table[]`, `prom_flags`, `string_to_mach()`, `prom_identify_arch()`, `get_system_type()`. Dependencies/integration: queries firmware root child via `child_component`, maps known `iname` strings to Linux names/flags, and panics on unknown systems. Risks/study: machine matching is string-exact and intentionally fatal when missing.
