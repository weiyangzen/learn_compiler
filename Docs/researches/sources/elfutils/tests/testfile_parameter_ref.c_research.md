# Research: sources/elfutils/tests/testfile_parameter_ref.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/testfile_parameter_ref.c`
Purpose: source for testing `GNU_parameter_ref` and cloned/specialized function debug info. Important symbols are global `volatile int vv`, non-inlined but cloneable `foo(int x, int y, int z)` computing locals from parameters, and `main` calling `foo` with both constants and variable-derived arguments. Integration role is generating parameter-reference expressions where some arguments are constant-propagated; risk is strong dependence on optimizer decisions.
