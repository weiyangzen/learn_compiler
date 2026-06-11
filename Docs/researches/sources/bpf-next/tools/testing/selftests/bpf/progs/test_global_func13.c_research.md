# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func13.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func13.c`
Negative test for passing a fabricated constant pointer (`0xbedabeda`) into a subprogram that conditionally dereferences it. Important symbols are `foo()` and the fixed bogus pointer. It integrates as verifier rejection of invalid scalar-to-pointer argument passing.
