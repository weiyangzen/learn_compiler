# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_funcs1.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_funcs1.c`
Purpose: first half of static-linker function-resolution tests across multiple object files. It defines local/global/weak functions (`subprog`, `set_output_val1`, `set_output_ctx1`, winning `set_output_weak`), uses weak shared globals `my_tid` and `syscall_id`, calls externs from file 2, and emits a BTF FUNC record through `kfunc_gen1()`. Study note: comments explain the “hidden visibility contamination” trick for context-dependent globals.
