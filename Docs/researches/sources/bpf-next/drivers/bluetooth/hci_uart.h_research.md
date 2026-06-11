# Research: sources/bpf-next/drivers/bluetooth/hci_uart.h

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_uart.h`
- Purpose: public internal header for HCI UART protocols and core glue.
- Important symbols/config: protocol IDs (`HCI_UART_QCA`, `HCI_UART_NOKIA`, etc.); `struct hci_uart_proto` callback ABI; `struct hci_uart` transport state; H4 receive descriptors `struct h4_recv_pkt` plus `H4_RECV_*` macros; flag bits for protocol/device state.
- Dependencies/integration: consumed by transport implementations and the common UART core; declares registration helpers, TX wakeup helpers, baudrate/flow-control helpers, and optional protocol init/deinit entry points gated by Kconfig.
- Risks/study notes: this header is effectively the ABI between UART protocol drivers and the common core; the `recv/enqueue/dequeue` contract and state-bit semantics are the key things to understand before reading protocol files.
