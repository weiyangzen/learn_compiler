# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern6.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern6.c`
Negative iterator test reading `ctx->value - 4`, i.e. a negative offset from the map value pointer. Its entire purpose is verifier failure coverage.
