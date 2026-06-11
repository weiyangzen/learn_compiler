# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_stacked_header_parse.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_stacked_header_parse.sh`
Regression test for infinite recursion in `bond_header_parse()` with stacked bonds and a non-Ethernet GRE slave. It sets up dummy -> GRE -> bond0 -> bond1, runs `tcpdump` on the top bond to trigger AF_PACKET cooked parsing, injects a GRE packet with Scapy, and treats a non-hanging capture as success; dependency risk is explicit (`tcpdump`, `python3`, `scapy`, `timeout`).
