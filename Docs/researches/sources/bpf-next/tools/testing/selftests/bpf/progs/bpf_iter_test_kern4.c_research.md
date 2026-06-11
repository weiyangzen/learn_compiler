# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern4.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_test_kern4.c`
`iter/bpf_map` test that selectively tracks two map IDs, records sequence numbers/access counts, optionally returns early via `ret1`, and fills the seq buffer `print_len` times. Integration role is seq-buffer retry/rewind behavior and iterator restart semantics.
