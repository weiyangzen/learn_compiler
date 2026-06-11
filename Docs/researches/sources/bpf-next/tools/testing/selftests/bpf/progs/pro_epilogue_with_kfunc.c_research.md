# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue_with_kfunc.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue_with_kfunc.c`
Purpose: extend prologue/epilogue testing to include extra kernel-function calls injected around the synthetic code. `test_kfunc_pro_epilogue()` has a single struct_ops entry, with `__xlated` expectations showing conditional kfunc branches before and after the main body, and `syscall_pro_epilogue()` asserts the final arithmetic result. Integration role is codegen coverage when pro/epilogue machinery itself calls kfuncs.
