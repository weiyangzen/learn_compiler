# Research: sources/bpf-next/drivers/bluetooth/hci_ldisc.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_ldisc.c`
- Purpose: Core HCI UART framework and tty line discipline glue. It registers per-protocol backends, owns `struct hci_uart`, bridges tty I/O to Bluetooth core, and initializes protocol modules at driver load.
- Important symbols: global `hup[]` protocol table; `hci_uart_register_proto()` / `_unregister_proto()`; `hci_uart_tx_wakeup()` and `hci_uart_write_work()` for serialized transmit; `hci_uart_register_dev()` and `hci_uart_set_proto()` for HCI device creation; `hci_uart_tty_*` line-discipline callbacks; `hci_uart_setup()` for generic speed setup and optional vendor autodetect.
- Configuration: supports protocol flags like `HCI_UART_RAW_DEVICE`, `HCI_UART_RESET_ON_INIT`, `HCI_UART_INIT_PENDING`, `HCI_UART_EXT_CONFIG`, `HCI_UART_VND_DETECT`; conditionally calls `*_init()` / `*_deinit()` for compiled-in protocol modules.
- Dependencies: tty line discipline API, HCI core, serdev-aware helpers in `struct hci_uart`, and vendor helpers `btintel`/`btbcm` for autodetection.
- Integration role: This is the hub every UART protocol plugs into. It manages protocol lifetime, locking (`proto_lock`), tx buffering, tty callbacks, HCI registration, and ioctl-based protocol selection for classic tty deployments.
- Risks: Concurrency is central: transmit work, tty close, protocol init, and receive callbacks all synchronize through flags and `proto_lock`. Incorrect flag transitions can expose use-after-close or missed wakeups. Protocols depend on the exact `PROTO_INIT`/`PROTO_READY` contract.
- Study notes: Start here to understand the common lifecycle, then read individual protocol files as pluggable `struct hci_uart_proto` implementations. `hci_uart_set_flow_control()` also explains tty-vs-serdev behavioral differences used elsewhere.
