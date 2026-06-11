# Research: sources/bpf-next/arch/arm64/kernel/reloc_test_syms.S

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/reloc_test_syms.S`
Purpose: assembly side of relocation tests, emitting code/data patterns that trigger specific AArch64 relocation types. Important symbols: `absolute_data*`, `signed_movw`, `unsigned_movw`, `relative_adrp*`, `relative_adr`, and `relative_data*`. Dependencies: linker-resolved symbols `sym*_abs`, `sym64_rel`, `memstart_addr`. Integration: callable micro-tests consumed by `reloc_test_core.c`. Study note: the `.quad/.long/.short` literals and `#:abs_g*` / `#:lo12:` syntaxes are the actual relocation sources worth mapping to emitted reloc entries.
