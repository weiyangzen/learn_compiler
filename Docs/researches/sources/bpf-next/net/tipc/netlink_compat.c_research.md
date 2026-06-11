# Research: sources/bpf-next/net/tipc/netlink_compat.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/netlink_compat.c`
- Purpose: legacy `tipc-config` compatibility layer that translates TLV-based commands/replies into modern generic-netlink operations and back.
- Important symbols/config: `ULTRA_STRING_MAX_LEN`, `TIPC_SKB_MAX`, `struct tipc_nl_compat_msg`, `tipc_add_tlv()`, `tipc_tlv_sprintf()`, generic dump/doit wrappers, and the big `tipc_nl_compat_handle()` command switch.
- Dependencies/integration: reuses current handlers from bearer/link/name-table/socket/node/net code plus `linux/tipc_config.h` TLV types. It preserves old userspace tooling without duplicating subsystem business logic.
- Risks: manual transcoding/formatting has lots of edge handling: bounded tailroom, TLV length math, nested attribute construction, string termination checks, and truncation behavior via `REPLY_TRUNCATED`; command semantics are partly textual, so format changes are ABI-sensitive.
- Study notes: the key pattern is `transcode legacy TLV -> build nested attrs -> call modern doit/dump -> format back`; follow that template rather than reading each command as standalone logic.
