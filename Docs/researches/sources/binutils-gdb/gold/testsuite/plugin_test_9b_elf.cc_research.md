# Research: sources/binutils-gdb/gold/testsuite/plugin_test_9b_elf.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_9b_elf.cc`
Purpose: ELF-side source for a plugin test involving devirtualization/type use. It defines class `A::print()` and `foo()` constructing `A` and printing messages; integration is to combine with an IR-side main that may or may not instantiate class `A`. Study note: iostream use ensures nontrivial symbol graphs.
