# Research: sources/bpf-next/net/openvswitch/flow.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/flow.h`
- Purpose: defines the in-kernel OVS flow key, flow/mask/action/stat structures, and extraction/stat APIs.
- Important symbols: `struct sw_flow_key`, `struct sw_flow`, `struct sw_flow_mask`, `struct sw_flow_actions`, `struct sw_flow_stats`, `enum sw_flow_mac_proto`, `enum ofp12_ipv6exthdr_flags`, `sw_flow_key_is_nd()`.
- Dependencies: uses Linux tunnel, NSH, conntrack-label, cpumask, RCU, and Ethernet/IP types; layout assumes long-aligned comparison in flow table code.
- Integration role: shared contract between packet parsing, netlink encode/decode, flow table hashing/masking, conntrack integration, and action execution.
- Risks: `struct sw_flow_key` has unions with overlapping protocol/conntrack fields; validity depends on EtherType/protocol context. Layout changes are high-risk because `flow_table.c` compares and hashes raw ranges of this struct.
- Study notes: `tun_opts` stores variable-length tunnel options right-aligned via `TUN_METADATA_OFFSET()`, which is important for wildcard matching efficiency. `SW_FLOW_KEY_INVALID` is carried in `mac_proto` as a validity bit.
