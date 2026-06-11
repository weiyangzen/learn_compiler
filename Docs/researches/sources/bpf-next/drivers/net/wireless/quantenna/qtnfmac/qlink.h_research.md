# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink.h`
- Purpose: wire-format ABI for Quantenna’s QLINK control plane between host driver and firmware/hardware. It defines protocol versioning, message headers, commands, responses, events, TLVs, and packed payload structs.
- Important symbols: `QLINK_PROTO_VER*`, `QLINK_ALIGN`, `QLINK_MSG_TYPE_*`, `struct qlink_cmd/resp/event`, large `enum qlink_cmd_type`, `enum qlink_event_type`, TLV IDs in `enum qlink_tlv_id`, and many `__packed` variable-tail structs (`payload[]`, `info[]`, `ies[]`).
- Dependencies: Linux wireless types from `<linux/ieee80211.h>` and kernel integer/endian macros; many fields mirror cfg80211/nl80211 concepts but are explicitly QLINK-local enums.
- Integration role: shared contract used by transport, command builders, parsers, and firmware. `struct qlink_tlv_hdr` plus `__struct_group`/`static_assert` makes TLV header layout ABI-sensitive.
- Risks: ABI drift is expensive here; enum reordering or struct layout changes break firmware compatibility. Many reserved bytes and variable-length tails require exact length/accounting. Packed structs can imply unaligned accesses if copied directly.
- Study notes: treat this as the protocol map. Follow specific command IDs such as `QLINK_CMD_START_AP`, `QLINK_CMD_CONNECT`, `QLINK_CMD_SCAN`, and matching event/response structs to understand runtime flows.
