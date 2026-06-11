# Research: sources/binutils-gdb/gas/testsuite/gas/elf/bad-size.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/bad-size.s`
Purpose: size-directive edge case where `_test_nop` is defined in `.text`, code switches to another executable section, then `.size _test_nop, .-_test_nop` is emitted. Integration role: cross-section size calculation diagnostics.
