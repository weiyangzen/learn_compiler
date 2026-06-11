# Research: sources/bpf-next/net/tipc/msg.h

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/msg.h`
- Purpose: protocol-format definition for TIPC headers, skb control block metadata, fragment/bundle/gap-ack structures, and nearly all inline field accessors.
- Important symbols/config: protocol version `TIPC_VERSION`; user/type namespaces (`MSG_FRAGMENTER`, `NAME_DISTRIBUTOR`, etc.); header size constants (`SHORT_H_SIZE`..`MAX_H_SIZE`); `struct tipc_skb_cb` grows crypto flags/contexts under `CONFIG_TIPC_CRYPTO`.
- Dependencies/integration: depends on `linux/tipc.h`, `core.h`, `sk_buff`, and endianness helpers. Every other TIPC transport/control file uses these inline getters/setters, so this header is effectively the wire ABI definition.
- Risks: heavy bitfield reuse by message class means the same word/bit positions have different meanings depending on `msg_user()`/`msg_type()`; short headers alias `orignode` to `prevnode`; `msg_importance()` and `msg_set_importance()` have special cases for fragment/bundler messages.
- Study notes: read by header word groups (`Word 0`, `Word 1`, etc.); keep track of which accessors recurse into inner headers for fragmenters (`msg_origport()`, `msg_link_selector()`), because that affects parsing assumptions elsewhere.
