# Research: sources/binutils-gdb/gold/testsuite/icf_safe_so_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_safe_so_test.cc`
Purpose: emits functions with varying visibilities and function-pointer usage for safe ICF in a shared-object context. Key symbols are `foo_prot`, `foo_hidden`, `foo_internal`, `foo_static`, `foo_glob`, `bar_glob`, `bar_static`, and `main` taking pointers to `foo_glob`/`bar_static`; integration is to test which bodies may fold under safe mode. Risk/study: comments encode x86-specific expectations.
