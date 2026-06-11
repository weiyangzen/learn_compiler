# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_get_stack_rawtp_err.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_get_stack_rawtp_err.c`
Intentional bad-usage test for `bpf_get_stack()` with invalid flags and zero buffer length. The program enters an infinite loop on expected error to make the negative path obvious. It is purely verifier/helper contract coverage; the risk is intentional nontermination if the helper unexpectedly succeeds.
