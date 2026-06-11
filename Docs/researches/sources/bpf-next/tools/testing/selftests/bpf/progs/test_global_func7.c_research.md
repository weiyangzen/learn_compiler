# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func7.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func7.c`
Simple positive mutability test: a global subprogram writes `skb->tc_index`, and the entry program calls it. This checks allowed ctx field writes survive across subprogram boundaries. There are no maps or side channels; success is just verifier acceptance.
