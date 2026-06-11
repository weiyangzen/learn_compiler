# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-ill.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-ill.s`
Purpose: negative test for illegal microMIPS constructs, including malformed `lwm` register ranges and invalid `li.s` forms. Important cases are mixed GPR/FPR ranges, reversed ranges, floating overflow (`2.0e1000`), and missing operands; risk is parser permissiveness.
