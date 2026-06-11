# Research: sources/bpf-next/include/net/bluetooth/mgmt.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bluetooth/mgmt.h`
Purpose: wire-format contract for the BlueZ management protocol between kernel Bluetooth core and management clients. It defines controller-independent opcodes, status codes, events, fixed/variable payload structs, and bitfields for settings/capabilities.

Important symbols/configuration: `MGMT_INDEX_NONE`, `MGMT_STATUS_*`, `struct mgmt_hdr`, `struct mgmt_tlv`, `struct mgmt_addr_info`, then a large opcode/event namespace `MGMT_OP_*` / `MGMT_EV_*`. Many payloads are `__packed` with explicit little-endian fields (`__le16`, `__le32`, `__le64`) and trailing flex arrays. Settings/capabilities are encoded as bitmasks such as `MGMT_SETTING_*`, `MGMT_ADV_FLAG_*`, `MGMT_PHY_*`.

Dependencies: relies on kernel Bluetooth base types/macros not shown here, especially `bdaddr_t`, `HCI_MAX_NAME_LENGTH`, `HCI_MAX_SHORT_NAME_LENGTH`, `HCI_MAX_AD_LENGTH`, `BIT()`, `__struct_group`, `offsetof`, and endian typedefs.

Integration role: ABI-critical header for mgmt command submission and async event decoding. It sits at the boundary between controller-management logic and any code that constructs/parses mgmt packets, including discovery, pairing, privacy, advertising, PHY config, mesh, and monitoring.

Risks: heavy use of packed structs plus flexible arrays means length validation is mandatory in consumers; wrong `*_SIZE` usage or endian handling will corrupt protocol parsing. Some commands/events have versioned or extended variants (`*_EXT_*`, OOB ext data, adv monitor RSSI, ext adv params/data), so feature negotiation matters. `struct mgmt_tlv` is guarded by a `static_assert`, indicating layout fragility.

Study notes: read this as a protocol catalog, not algorithmic code. Group it mentally into controller info/settings, key material loading, pairing/auth, discovery, advertising, mesh, and event notifications. The size macros define minimum fixed prefixes before variable-length tails.
