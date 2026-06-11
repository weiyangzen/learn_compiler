# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/reloc.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/reloc.s`
Purpose: master relocation syntax/encoding coverage for LoongArch. Important symbols/config: `%b16/%b21/%b26`, `%abs_*`, `%pc_*`, `%got_*`, `%ie/%ld/%gd/%le*`, `%desc*`, and addend-bearing variants plus new TLS `_r` reloc forms. Dependencies/integration: central test of assembler relocation-expression parser and emitted relocation types. Risks/study notes: use this as the primary relocation reference; the addend half is especially important.
