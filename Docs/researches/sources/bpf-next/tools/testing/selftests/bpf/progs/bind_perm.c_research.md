# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bind_perm.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind_perm.c`
Permission-bypass bind hook test: `bind_prog()` returns `1|2` when binding TCP port `111`, indicating allow plus `CAP_NET_BIND_SERVICE` bypass semantics, otherwise plain allow. Small but important integration point for cgroup bind4/bind6 permission handling; main study note is that return bits encode policy beyond simple allow/deny.
