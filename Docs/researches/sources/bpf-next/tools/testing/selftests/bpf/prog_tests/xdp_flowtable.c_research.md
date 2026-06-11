# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_flowtable.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_flowtable.c`
- Purpose: validates `bpf_xdp_flow_lookup` behavior against nftables flowtables in a routed veth/dummy topology.
- Important symbols/config: creates TX/RX namespaces plus forwarding dummy/veth devices, configures nft flowtable and forwarding rules for UDP port `12345`, attaches `xdp_flowtable_do_lookup`, sends `N_PACKETS` UDP packets, and checks a `stats` map counter.
- Dependencies/integration: depends on `nft` tool availability, `xdp_flowtable.skel.h`, namespace helpers, and a simple map ABI (`stats[0]`).
- Risks/study notes: very environment-sensitive because nftables and forwarding must work; the assertion allows a small miss (`>= N_PACKETS - 2`), acknowledging timing/flow establishment variance.
