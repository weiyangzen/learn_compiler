# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func8.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func8.c`
Positive test for a trivial global subprogram calling a helper and returning a random value. `global_func8()` branches on `foo(skb)` to ensure normal call/return flow works in `cgroup_skb/ingress`. It is mostly a smoke test for global-function lowering.
