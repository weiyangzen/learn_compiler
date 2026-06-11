# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue_goto_start.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pro_epilogue_goto_start.c`
Purpose: variant of the struct_ops prologue/epilogue test where the main program uses backward gotos to the start. The three naked programs and syscall wrappers verify that inserted prologue/epilogue logic still yields the expected translated layout and return values. Risk is intentionally brittle to instruction placement changes.
