# Research: sources/bpf-next/include/uapi/linux/dns_resolver.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dns_resolver.h`
- Describes a packed binary payload format for DNS resolver results, centered on `dns_payload_header`, `dns_server_list_v1_header`, `dns_server_list_v1_server`, and `dns_server_list_v1_address`, with enums for content type, address family, protocol, record source, and lookup status.
- This is an ABI/schema header, not an active API surface; risks are layout sensitivity from `__packed`, implicit little-endian comments on `__u16` fields, and variable-length trailing name/address records that must be parsed exactly.
