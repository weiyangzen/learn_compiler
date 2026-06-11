# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/epilogue_tailcall.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/epilogue_tailcall.c`
Purpose: struct_ops epilogue behavior test for subprogs and tail calls. Important symbols are helper `subprog()`, program `test_epilogue_subprog`, prog-array map `epilogue_map`, tail-calling `test_epilogue_tailcall()`, two `.struct_ops.link` instances, and syscall driver `syscall_epilogue_tailcall()`; integration is with testmod epilogue hooks, and study should focus on whether tailcalls/subprogs preserve epilogue semantics.
