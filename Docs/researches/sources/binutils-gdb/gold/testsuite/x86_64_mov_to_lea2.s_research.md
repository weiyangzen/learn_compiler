# Research: sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea2.s

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea2.s`
- Purpose: tests GOTPCREL access against `_DYNAMIC` instead of a normal function symbol.
- Important symbols/configuration: only `_start` is defined; it loads `_DYNAMIC@GOTPCREL(%rip)` into `%rax` and `%r26`.
- Dependencies: linker-provided `_DYNAMIC` symbol and x86-64 GOTPCREL relocation handling.
- Integration role: checks whether gold relaxes references to a dynamic-linker-related symbol the same way as ordinary localizable targets.
- Risks: behavior is inherently tied to linker symbol treatment rather than plain assembly semantics.
- Study notes: useful as a “special symbol” case beside ordinary `foo` cases.
