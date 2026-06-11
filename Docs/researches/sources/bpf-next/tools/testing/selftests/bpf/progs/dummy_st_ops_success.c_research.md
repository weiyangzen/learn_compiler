# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/dummy_st_ops_success.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/dummy_st_ops_success.c`
Purpose: positive struct_ops sample validating nullable arguments, argument marshalling, and sleepable member attachment. Key symbols are `test_1()`, `test_2()`, `test_sleepable()`, global `test_2_args[]`, and exported `dummy_1`; study notes should focus on the inline asm in `test_1()` preserving the nullable check and on struct_ops field-to-program wiring.
