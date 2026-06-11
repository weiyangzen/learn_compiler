# Research: sources/bpf-next/drivers/bluetooth/hci_serdev.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_serdev.c`
- Purpose: shared serdev transport glue for HCI UART protocols, bridging `serdev_device` callbacks and the generic Bluetooth `hci_dev` lifecycle.
- Important symbols/config: `hci_uart_write_work()` drains protocol TX queues into `serdev_device_write_buf`; `hci_uart_register_device_priv()` allocates/registers `hci_dev`; `hci_uart_open/close/flush/send_frame/setup()` are the HCI-facing methods; `hci_serdev_client_ops` wires RX/TX wakeups from serdev.
- Dependencies/integration: all serdev Bluetooth UART protocols (`QCA`, `Nokia`, etc.) register through this layer using `struct hci_uart_proto`; it relies on protocol-supplied `open/close/setup/recv/enqueue/dequeue`.
- Risks/study notes: partial-write handling is done via `hu->tx_skb`; `HCI_QUIRK_NON_PERSISTENT_SETUP` changes port-open semantics materially; `hci_uart_setup()` may set init/oper baudrates before vendor `setup()`, so protocol-specific expectations must match this sequencing.
