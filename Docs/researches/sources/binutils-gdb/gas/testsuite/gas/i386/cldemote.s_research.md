# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cldemote.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cldemote.s`
Purpose: positive test for 32-bit `cldemote`. It only checks register-indirect and indexed memory operands in both syntaxes, so this is a narrow parser/encoder acceptance case. Study note: operand type is always memory byte, despite no data-width effect in semantics.
