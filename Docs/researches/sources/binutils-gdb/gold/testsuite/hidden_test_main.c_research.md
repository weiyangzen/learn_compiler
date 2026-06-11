# Research: sources/binutils-gdb/gold/testsuite/hidden_test_main.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/hidden_test_main.c`
Purpose: main executable defining functions with four ELF visibilities and calling into `lib1()`. Key configuration is GCC `visibility` attributes on `main_default`, `main_hidden`, `main_internal`, and `main_protected`; integration is the counterpart to `hidden_test_1.c`. Risk/study: this test encodes visibility semantics directly in source attributes, so compiler support is required.
