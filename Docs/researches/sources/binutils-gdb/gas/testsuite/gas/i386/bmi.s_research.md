# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bmi.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bmi.s`
Purpose: positive test for 32-bit BMI instructions and operand permutations. Important symbols are `tzcnt`, `andn`, `bextr`, `blsi`, `blsmsk`, and `blsr`, each exercised with register and memory operands in both AT&T and Intel syntax. Risk is mostly operand-order interpretation, especially for three-operand forms whose source ordering differs by syntax.
