# Research: sources/bpf-next/include/net/bluetooth/hci_mon.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/hci_mon.h`
- Purpose: monitor-channel framing definitions for HCI traffic tracing and control observation.
- Important symbols: `struct hci_mon_hdr`, event opcodes like `HCI_MON_COMMAND_PKT`, `HCI_MON_EVENT_PKT`, `HCI_MON_ISO_*`, `HCI_MON_DRV_*`, plus payload structs `hci_mon_new_index` and `hci_mon_index_info`.
- Dependencies/integration: consumed by monitor sockets/channels declared elsewhere; relies on `bdaddr_t` from Bluetooth headers.
- Risks/study notes: this is another ABI surface. Monitor opcode coverage includes driver packets, implying the monitoring plane can observe both standard HCI and newer driver-command traffic.
