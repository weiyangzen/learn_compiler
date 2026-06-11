# Research: sources/binutils-gdb/gas/testsuite/gas/all/test-gen.c

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/all/test-gen.c`
Reusable C infrastructure for generating assembler/disassembler tests: defines `insn_data`, `func_arg`, `func`, `group_t`, many operand-generation helpers, random-order tables, and `output_insns/output_groups`. It is a key local dependency for generator-based tests; study note: the design intentionally couples emitted assembly text, expected disassembly regex, and encoded bits in one pipeline.
