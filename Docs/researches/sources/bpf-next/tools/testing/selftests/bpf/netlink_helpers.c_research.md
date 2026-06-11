# Research: sources/bpf-next/tools/testing/selftests/bpf/netlink_helpers.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/netlink_helpers.c`
Userspace helper implementation for rtnetlink socket setup, send/receive, and attribute construction. Core functions are `rtnl_open[_byproto]`, `rtnl_talk()`, receive buffering logic with peek/truncation handling, and `addattr*`/nesting helpers. It depends on `netlink_helpers.h`, Linux netlink headers, and synchronous request/ACK semantics. Study note: the code is intentionally low-level and fatal in some malformed-message cases (`exit(1)`), which is acceptable for test infrastructure but unsuitable as a reusable library.
