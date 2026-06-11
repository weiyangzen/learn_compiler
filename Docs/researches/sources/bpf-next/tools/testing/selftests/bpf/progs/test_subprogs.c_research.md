# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs.c`
- Purpose/integration: multi-program/multi-subprogram object stressing BPF function calls, repeated section names, CO-RE relocations, and `bpf_loop()` pseudo-func handling.
- Key symbols/deps/risks: map `array`, subprograms `sub1..sub5`, `get_task_tgid`, globals `res1..res4`, and programs `prog1..prog4`. Comments embed expected arithmetic, making this a precise functional selftest; CO-RE reads from `task_struct` are part of the point.
