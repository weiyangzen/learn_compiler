# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func4.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func4.c`
Positive version of the call-depth test with eight frames instead of nine. The chain `f7`→…→`f1` stays within the verifier limit and should load successfully. Its role is to bracket the call-depth boundary.
