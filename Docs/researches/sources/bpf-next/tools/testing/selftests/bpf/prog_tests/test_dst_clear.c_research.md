# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_dst_clear.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_dst_clear.c`
- Purpose: verifies a TCX-attached BPF program sees an skb destination entry and clears it for a loopback UDP send.
- Key symbols: `IPV4_IFACE_ADDR`, `UDP_TEST_PORT`; BPF-visible results are `skel->bss->had_dst` and `dst_cleared`.
- Execution path: loads `test_dst_clear`, adds `1.0.0.1/8` to `lo`, attaches `dst_clear` to loopback with `bpf_program__attach_tcx()`, sends a UDP datagram to that address, then asserts the BPF program observed and cleared the dst.
- Dependencies/integration: uses `network_helpers.h` for `make_sockaddr()`, system `ip` tooling through `SYS()`, and loopback interface index via `if_nametoindex("lo")`.
- Risks/study notes: test mutates loopback addressing and assumes `ip`/TCX support; cleanup only destroys the skeleton, so address teardown is left to harness/environment.
