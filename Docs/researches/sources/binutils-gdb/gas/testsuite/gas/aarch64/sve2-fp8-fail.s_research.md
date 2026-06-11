# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-fp8-fail.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-fp8-fail.s`
Negative test for SVE FP8 conversion instructions using macros `cvt_pat1` and `cvt_pat2` to systematically generate invalid destination widths, source widths, register-range alignment, and illegal predicate use. This depends on macro expansion plus FP8 feature-aware operand validation; the main study point is how much of the rule set is width-driven versus structural.
