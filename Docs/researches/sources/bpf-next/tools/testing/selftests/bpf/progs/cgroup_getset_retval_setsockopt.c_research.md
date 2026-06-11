# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_setsockopt.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_getset_retval_setsockopt.c`
`cgroup/setsockopt` counterpart to the getsockopt file, with programs testing observation of inherited retval and setting `-EUNATCH`/`-EISCONN`/legacy EPERM-style denial. Main study point is that returning `0` vs `1` interacts with set-retval semantics.
