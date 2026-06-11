# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/power6-dfp.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/power6-dfp.s`
Purpose: large positive coverage for POWER6 decimal floating-point ISA. Symbols/config: `dadd/dsub/dmul/ddiv`, comparisons/tests, quantize/round/convert, BCD encode/decode, exponent insert/extract, scale ops. Integration role: validates DFP opcode table and operand variants including dotted forms and immediate control fields. Risks/study: good syntax map for PPC DFP, especially `q` suffixed quad variants.
