# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/diagnostic.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/diagnostic.s`
Massive negative corpus targeting diagnostic quality: syntax errors, range errors, bad registers, invalid address forms, unsupported relocations, weird aliases, unpredictable load/store cases, and many optional-operand edge cases. This is less about one feature than about parser and semantic error reporting across GAS AArch64; the study note is that it doubles as a catalog of assembler validation rules.
