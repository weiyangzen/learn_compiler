# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_funcs.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_funcs.c`
Purpose: validates linked BPF functions and weak symbol behavior when multiple raw-tracepoint handlers are force-enabled. Important symbols are autoloading `handler1` and `handler2`, rodata `my_tid`, BSS `syscall_id`, and expected outputs `output_val*`, `output_ctx*`, `output_weak*`. Dependencies: `linked_funcs.skel.h` and a `SYS_getpgid` trigger. Risks/study notes: this is a compact integration test for linked subprogram composition, with weak-function resolution observable through `output_weak1` vs untouched `output_weak2`.
