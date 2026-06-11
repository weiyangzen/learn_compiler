# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/reloc-uw.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/reloc-uw.s`
Purpose: macro-based test that unwind-related symbol/procedure definitions work for both `global` and `weak` symbol types. Dependencies/integration: `.proc`, `.<type>`, `.unwentry`, and `br.ret` are combined via macro `uw`. Risks/study notes: mostly directive integration; macro expansion and weak/global symbol decoration are the main parser paths.
