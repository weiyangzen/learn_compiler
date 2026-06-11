# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func2.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func2.c`
Positive counterpart to `test_global_func1.c`, with reduced `MAX_STACK` sized to fit verifier limits even across nested calls. Key symbols are the same `f0`–`f3` chain and volatile buffers. It proves the stack accounting logic accepts the borderline-valid case.
