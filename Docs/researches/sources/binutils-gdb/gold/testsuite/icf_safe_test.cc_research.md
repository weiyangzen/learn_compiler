# Research: sources/binutils-gdb/gold/testsuite/icf_safe_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_safe_test.cc`
Purpose: base executable for `--icf=safe`. It defines class `A` with trivial ctor/dtor, global `A a`, identical `kept_func_1/2/3`, and takes the pointer to `kept_func_3`; integration is to ensure only ctor/dtor folding, with possible arch-specific folding of `kept_func_1/2`. Study note: pointer-taking is the key semantic blocker for safe folding.
