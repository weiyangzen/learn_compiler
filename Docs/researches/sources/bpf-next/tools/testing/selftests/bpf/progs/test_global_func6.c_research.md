# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func6.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func6.c`
Another negative context test: `f2()` passes `skb + 1` to `f3()`, intentionally modifying the context pointer. The verifier should reject it with “modified ctx ptr R2”. This isolates that even typed ctx pointers lose validity after arithmetic.
