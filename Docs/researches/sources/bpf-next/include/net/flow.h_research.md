# Research: sources/bpf-next/include/net/flow.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/flow.h`
- Purpose: core flow-description types for routing/output lookup, shared across IPv4/IPv6/tunnel paths.
- Important symbols: `struct flowi_common` carries common selectors (`oif/iif`, mark, `dscp_t`, proto, flags, security ID, UID, multipath hash, tunnel key); `struct flowi4`/`flowi6` add address and L4-union fields; `FLOWI_FLAG_*` encode relaxed source-port/source-address and known-next-hop behavior.
- Dependencies/integration: depends on `inet_dscp.h` to strip ECN when storing DSCP; `flowi4_init_output()` hardwires `flowi4_iif = LOOPBACK_IFINDEX`, showing output lookups are modeled as locally originated traffic.
- Risks/study notes: many field aliases are macros over embedded structs, so layout is ABI-like and easy to misuse if refactored; note the explicit address grouping comments and long-word alignment attributes, which matter for hashing/copies.
