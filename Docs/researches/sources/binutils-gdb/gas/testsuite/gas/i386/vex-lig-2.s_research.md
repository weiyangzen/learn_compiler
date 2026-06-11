# Research: sources/binutils-gdb/gas/testsuite/gas/i386/vex-lig-2.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/vex-lig-2.s`
Checks non-LIG VEX instructions under `-mavxscalar=256`, using `{vex3}` and `{store}` modifiers plus BMI/BMI2/TBM ops; role is ensuring scalar-width policy does not incorrectly widen instructions and that VEX2/VEX3 selection remains stable; risk is hidden dependence on assembler options during encoding.
