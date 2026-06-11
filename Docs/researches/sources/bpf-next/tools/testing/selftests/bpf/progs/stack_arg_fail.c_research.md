# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_fail.c`
Purpose: negative stack-argument and `r11` usage tests. On supported feature builds it checks rejection of a large struct-by-value kfunc stack arg and multiple illegal `r11` ALU/load/store patterns via naked assembly; otherwise it exposes a dummy success program. Integration role is verifier boundary coverage for the new calling convention.
