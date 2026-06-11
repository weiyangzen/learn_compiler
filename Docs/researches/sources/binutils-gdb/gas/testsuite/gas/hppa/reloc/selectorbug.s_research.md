# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/selectorbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/selectorbug.s`
- Purpose: Selector parsing coverage inside data and procedure metadata contexts.
- Important symbols/configuration: Data symbol `intVec_error_handler` stores `.word P%default_intVec_error_handler__FPCc`; code symbol `foo` is a small exported procedure with `.stabd`.
- Dependencies/integration: Combines procedure-label relocation with debug directive emission.
- Risks/study notes: Small cross-feature test: relocation selectors must coexist with stabs and proc directives.
