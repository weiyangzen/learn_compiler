# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bad-size.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bad-size.s`
Purpose: size-directive edge case across section switches. `_test_nop` starts in `.text`, code moves into another executable section, then `.size _test_nop, .-_test_nop` spans that transition; this checks how GAS computes symbol size when the current location counter is no longer in the defining section. Risk is miscomputed or rejected ELF symbol size metadata.
