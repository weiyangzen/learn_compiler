# Research: sources/bpf-next/include/net/bluetooth/hci.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/hci.h`
- Purpose: Bluetooth HCI protocol definition header. It encodes wire-visible constants, command/event opcodes, packet/header layouts, controller features, error codes, and many packed payload structs.
- Important symbols: device/notify/bus enums, quirk and flag enums, timeout constants, packet types, link/PHY/feature bits, hundreds of `HCI_OP_*` command codes with matching `hci_cp_*` / `hci_rp_*` structs, `HCI_EV_*` event codes with payload structs, and helpers like `hci_opcode_pack()`, `hci_handle_pack()`, `hci_cpu_to_le24()`.
- Dependencies/integration: this is the protocol ABI consumed by HCI core, drivers, monitor sockets, management plane, and upper Bluetooth protocols. Many later headers use these constants directly (`hci_core.h`, `hci_sync.h`, `hci_drv.h`).
- Integration role: canonical source of packed on-the-wire layouts. Flexible arrays with `__counted_by` appear throughout newer commands/events, showing attention to bounds-aware parsing.
- Risks/study notes: extremely ABI-sensitive. Endianness, packing, and exact sizes matter. The header mixes stable legacy BR/EDR definitions with newer LE ISO, periodic advertising, and channel sounding additions, so feature gating in runtime code must be studied alongside these declarations.
