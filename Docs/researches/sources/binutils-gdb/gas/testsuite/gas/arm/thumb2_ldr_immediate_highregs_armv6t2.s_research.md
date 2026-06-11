# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_highregs_armv6t2.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_highregs_armv6t2.s`
Focused constant-materialization rules test: some `ldr =imm` cases must become `mov.w`, some `movw`, and `sp/pc` cases must remain literal loads because immediate moves would be unpredictable. The comments are the study guide; risk is assembler choosing a semantically wrong optimization.
