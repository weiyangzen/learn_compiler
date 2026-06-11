# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_l4lb_noinline.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_l4lb_noinline.c`
Functionally similar to `test_l4lb.c`, but many helpers are `__noinline` to stress verifier interprocedural analysis and global-function call support. The special check in `get_packet_dst()` hardcodes expected hashes for known IPv4/IPv6 packets. It is mostly a verifier/codegen variant of the same L4LB logic.
