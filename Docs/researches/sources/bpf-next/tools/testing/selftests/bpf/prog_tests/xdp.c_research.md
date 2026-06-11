# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp.c`
- Purpose: packet-level smoke test for the classic XDP IP tunnel sample object.
- Important symbols/config: loads `./test_xdp.bpf.o`, seeds the `vip2tnl` map with IPv4/IPv6 tunnel entries, test-runs against `pkt_v4` and `pkt_v6`, and inspects rewritten protocol fields in the returned buffer.
- Dependencies/integration: relies on packet fixtures and helper types from `network_helpers.h` / test headers (`struct vip`, `struct iptnl_info`, `pkt_v4`, `pkt_v6`).
- Risks/study notes: no skeleton is used here; it validates observable packet rewrite results (`XDP_TX`, output sizes, encapsulation protocol headers) rather than internal state.
