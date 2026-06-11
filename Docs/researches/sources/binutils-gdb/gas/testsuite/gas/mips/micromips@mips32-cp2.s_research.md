# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips@mips32-cp2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips@mips32-cp2.s`
Purpose: microMIPS MIPS32-derived coprocessor-2 regression covering `bc2*`, `cfc2`, `ctc2`, `mfc2`, `mtc2`, and raw `cop2` immediate encoding. Important detail is the explicit note that cp2 ranges differ in microMIPS and that no `sel` form is used; risk is opcode-space confusion with cp0/fpu forms.
