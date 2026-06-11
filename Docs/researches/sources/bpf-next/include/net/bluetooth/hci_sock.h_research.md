# Research: sources/bpf-next/include/net/bluetooth/hci_sock.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/hci_sock.h`
- Purpose: user/kernel socket ABI for raw HCI sockets and ioctl-based device management.
- Important symbols: socket options (`HCI_DATA_DIR`, `HCI_FILTER`, `HCI_TIME_STAMP`), `sockaddr_hci`, channel IDs (`RAW`, `USER`, `MONITOR`, `CONTROL`, `LOGGING`), `struct hci_filter`, ioctl numbers (`HCIDEVUP`, `HCIGETDEVINFO`, `HCIINQUIRY`, etc.), and request/response structs such as `hci_dev_info`, `hci_conn_info`, `hci_inquiry_req`.
- Dependencies/integration: bridges BlueZ kernel internals to userspace ioctls and raw sockets; `hci_core.h` exports the implementations behind many of these requests.
- Risks/study notes: stable userspace ABI territory. Struct sizes, field ordering, and ioctl numbers must not drift.
