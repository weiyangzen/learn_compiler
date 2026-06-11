# Research: sources/binutils-gdb/gas/testsuite/gas/score/arith_32.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/score/arith_32.s`
Purpose: S+core relaxation coverage for arithmetic ops and `addi`. Symbols/config: includes `relaxation_macro.h`; macro `_arith_op_pattern` tests 32-bit forms, transform candidates, and “shouldn’t alter” cases. Dependencies/integration: macro-driven relaxation harness. Risks/study: good canonical pattern file for this subdirectory.
