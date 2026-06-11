# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdpwall.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdpwall.c`
- **Purpose:** XDP firewall/parser for IPv6 and optional UDP/GUE encapsulated inner IPv4/IPv6 traffic, with lookup helpers for address/port filters.
- **Key symbols/config:** Address maps `v6_addr_map`, `v4_addr_map`, `v4_lpm_val_map`; port maps `tcp_port_map`, `udp_port_map`; packet metadata structs `pkt_info` and `fw_match_info`; main path `edgewall()`.
- **Dependencies/integration/risk notes:** Uses `ETH_P_IPV6` only and drops all non-IPv6 outer traffic; decodes GUE on UDP dst port `6666`. The computed match results are mostly unused in the final policy: current behavior is effectively “pass ICMPv6 and non-SYN TCP, drop everything else,” so this looks like a targeted selftest/parser scaffold, not a complete firewall. Inner IPv4 GUE handling assumes fixed `sizeof(struct iphdr)` for transport offset, so IPv4 options would misalign parsing.
