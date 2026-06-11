# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bmi2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bmi2.s`
Purpose: positive test for 32-bit BMI2 instructions. It covers immediate `rorx`, three-operand `mulx`/`pdep`/`pext`, and source-order-sensitive `bzhi`/`sarx`/`shlx`/`shrx` in both syntaxes with memory/register variants. Integration role is parser plus encoder coverage for multi-operand integer extensions; risk is incorrect swapping of source positions between AT&T and Intel forms.
