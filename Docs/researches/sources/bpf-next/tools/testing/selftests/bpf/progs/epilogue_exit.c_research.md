# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/epilogue_exit.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/epilogue_exit.c`
Purpose: struct_ops epilogue translation test ensuring exits and `gotol` route through generated epilogue correctly. Key symbols are `test_epilogue_exit()` with detailed `__xlated` expectations, struct_ops link `epilogue_exit`, and syscall drivers `syscall_epilogue_exit0/1()`; dependencies include test kmodule interfaces, and the main risk is exact JIT/translator/verifier instruction layout sensitivity.
