# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_getsockopt.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_getsockopt.c`
`cgroup/getsockopt` tests around `bpf_get_retval()`/`bpf_set_retval()`: `get_retval`, `set_eisconn`, and `clear_retval`, with `page_size` guarding large optvals. Integration role is hook return-value propagation semantics.
