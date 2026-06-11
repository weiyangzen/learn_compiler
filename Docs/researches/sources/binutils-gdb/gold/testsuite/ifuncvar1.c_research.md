# Research: sources/binutils-gdb/gold/testsuite/ifuncvar1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncvar1.c`
Purpose: tests a global variable initialized to a hidden IFUNC symbol. Key symbols are `didit`, `doit`, hidden IFUNC export `foo`, and resolver `get_foo()` returning `&doit`; integration is the provider side for variable-initialization semantics. Study note: this stresses address materialization of IFUNCs, not just calls.
