# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_proto.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_proto.c`
This is the transport-protocol registry and per-netns protocol-data manager for IPVS. Important symbols are the static hash table `ip_vs_proto_table`, global/proto-netns register/unregister helpers, exported lookups `ip_vs_proto_get` and `ip_vs_proto_data_get`, timeout-table duplication, state-name formatting, debug packet printers, and netns init/cleanup that wires in compiled protocols (`TCP`, `UDP`, `SCTP`, `AH`, `ESP`). Dependencies are on protocol descriptor objects declared elsewhere and `netns_ipvs` per-netns storage. Integration role is foundational: schedulers and conn logic rely on protocol-specific hooks obtained through this registry. Risk is mostly initialization/cleanup ordering and compile-time feature matrix differences from the `CONFIG_IP_VS_PROTO_*` gates.
