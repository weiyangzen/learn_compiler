# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_stack_map.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_stack_map.c`
- Purpose/integration: wrapper that instantiates a generic queue/stack test body with `MAP_TYPE` set to `BPF_MAP_TYPE_STACK`.
- Key symbols/deps/risks: all behavior comes from `test_queue_stack_map.h`; this file exists to compile the stack flavor only.
