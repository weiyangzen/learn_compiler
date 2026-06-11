# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_funcs2.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_funcs2.c`
Purpose: second half of the linked-function tests. It defines `set_output_val2`, `set_output_ctx2`, a losing weak `set_output_weak`, calls back into file 1 from `handler2`, and emits `kfunc_gen2()`. Integration role: together with `linked_funcs1.c`, this validates cross-object calls, weak symbol winner selection, and CO-RE relocations inside weak functions.
