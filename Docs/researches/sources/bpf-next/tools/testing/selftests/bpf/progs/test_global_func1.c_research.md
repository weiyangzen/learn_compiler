# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func1.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func1.c`
Negative verifier test for combined stack depth across multiple global subprogram calls. Important symbols are `MAX_STACK`, `f0`–`f3`, large volatile stack buffers, and the `__failure __msg("combined stack size of 3 calls is")` annotation. Its integration role is verifier call-stack accounting; the study note is that multiple independent calls in one entry program accumulate stack depth.
