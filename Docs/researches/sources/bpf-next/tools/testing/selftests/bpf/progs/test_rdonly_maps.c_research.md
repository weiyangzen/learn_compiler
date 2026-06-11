# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_rdonly_maps.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_rdonly_maps.c`
Read-only global-data loop-analysis test using a const array in `.rodata`. Three raw tracepoint programs cover a loop skipped immediately, a partially traversed loop with verifier-proved termination, and a full counted loop. It integrates as verifier loop reasoning over read-only memory contents.
