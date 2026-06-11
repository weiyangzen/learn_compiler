# Research: sources/bpf-next/samples/bpf/sockex2_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sockex2_kern.c`
More advanced socket-filter sample with a custom flow dissector that handles VLAN, IPv4/IPv6, GRE, IPIP, and nested encapsulation to derive a destination-address-based key. It stores `{packets, bytes}` per destination in `hash_map`, with helpers like `parse_ip`, `parse_ipv6`, and `flow_dissector`. Dependencies are legacy load helpers and many network header definitions. Risk is parser complexity: manual encapsulation walking is easy to break and only partially handles protocol variants.
