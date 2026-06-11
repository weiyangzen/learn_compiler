# Research: sources/bpf-next/tools/testing/selftests/bpf/netlink_helpers.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/netlink_helpers.h`
Declares the rtnetlink helper API and `struct rtnl_handle`. Important contents are handle flags, `nl_ext_ack_fn_t`, and helper prototypes for request submission and attribute building. Integration role is shared infrastructure for selftests needing raw rtnetlink control paths. Risk is narrow abstraction: only a subset of iproute2-style functionality is exposed.
