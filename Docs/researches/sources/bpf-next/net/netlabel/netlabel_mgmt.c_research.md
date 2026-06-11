# Research: sources/bpf-next/net/netlabel/netlabel_mgmt.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_mgmt.c`
- Purpose: Generic Netlink management family for adding/removing/listing domain mappings and querying supported protocols/version.
- Important symbols: global `atomic_t netlabel_mgmt_protocount`; `netlbl_mgmt_add_common()` builds `struct netlbl_dom_map` from Netlink attrs; `netlbl_mgmt_listentry()` serializes mappings; command handlers `add/remove/listall/adddef/removedef/listdef/protocols/version`; `netlbl_mgmt_gnl_family`.
- Dependencies: domain hash, CIPSO/CALIPSO DOI lookup/ref APIs, Generic Netlink, audit plumbing.
- Integration role: user-space administration entrypoint for domain-policy configuration, separate from protocol-specific DOI families.
- Risks: `netlbl_mgmt_add_common()` mutates `entry->def.type` to `NETLBL_NLTYPE_ADDRSELECT` after using the original protocol to populate selector subentries; family/address validation rejects mixed IPv4/IPv6 selector input; resource cleanup must release DOI refs on all error paths.
- Study notes: `PROTOCOLS` enumerates compiled-in protocol families rather than current configuration state, while `netlbl_enabled()` elsewhere reflects configured state via `netlabel_mgmt_protocount`.
