# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_tables.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_tables.h`
Purpose: primary `nf_tables` UAPI/ABI header for netlink control of tables, chains, rules, sets, expressions, objects, flowtables, and trace events. Important symbols: `enum nf_tables_msg_types`, large families of `NFTA_*` attribute enums, register/verdict enums, object IDs, size/name limits; dependencies are netlink/NLA conventions and external families like conntrack/NAT types referenced in comments. Integration role: shared schema for nft userspace and kernel parsers; risks/study notes: enum order and numeric values are ABI, many nested attributes are type-coupled, compatibility aliases (`NFT_BITWISE_BOOL`, old register layout) matter when decoding older rulesets.
