# Research: sources/bpf-next/drivers/bluetooth/hci_nokia.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_nokia.c`
- Purpose: serdev-based HCI UART driver for Nokia H4+ transport, including Nokia-specific negotiation/alive/radio packet handling, GPIO-controlled reset/wakeup, runtime PM, and firmware download for BCM2048/TI1271 parts.
- Important symbols/config: `struct nokia_bt_dev`; packet structs `hci_nokia_neg_*` and `hci_nokia_alive_*`; `nokia_setup()` state machine (`nokia_reset` -> `nokia_send_negotiation` -> `nokia_send_alive_packet` -> `nokia_setup_fw`); `nokia_recv_pkts[]`; OF match `"nokia,h4p-bluetooth"`; runtime PM hooks toggle UART flow control.
- Dependencies/integration: plugs into `hci_uart` via `nokia_proto`; uses serdev, GPIO, clock, firmware loader, Bluetooth H4 reassembly, and Broadcom helper `btbcm_set_bdaddr`; receives vendor packets through `h4_recv_buf()` and forwards normal HCI traffic to the core.
- Risks/study notes: setup is timing-sensitive (`CTS`, baud changes, completion timeouts, word alignment); firmware parser only actively executes `HCI_COMMAND_PKT` records and silently skips Nokia packet types; power-state booleans (`tx_enabled`, `rx_enabled`, `initialized`) are central to correct PM/wakeup behavior.
