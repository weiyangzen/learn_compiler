# Research: sources/bpf-next/drivers/bluetooth/hci_ath.c

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_ath.c`
- Purpose: Atheros AR300x HCI UART protocol driver extending H4 with simple power-management-aware transmit wakeup behavior.
- Important symbols/config:
  - `struct ath_struct`: owns `hci_uart`, current sleep state, RX skb, TX queue, and work item.
  - `ath_wakeup_ar3k()`: toggles RTS and checks CTS to wake the controller.
  - `ath_hci_uart_work()`: deferred context-switch logic that wakes sleeping hardware before allowing TX.
  - Vendor programming helpers: `ath_vendor_cmd()` and `ath_set_bdaddr()` using opcode `0xfc0b` with `struct ath_vendor_cmd`.
  - TX path: `ath_enqueue()` prepends packet type, drops SCO packets entirely, tracks `HCI_OP_ATH_SLEEP` to update `cur_sleep`, and schedules wakeup work.
- Dependencies/integration:
  - Uses `hci_uart`, TTY modem control operations, and H4 receive parsing.
  - Registers as `HCI_UART_ATH3K` protocol and exposes `set_bdaddr`.
- Risks:
  - Depends on proper hardware flow control; `ath_open()` rejects devices without it.
  - TTY modem-control wake sequence is timing-sensitive and hardware-specific.
  - Dropping SCO packets is intentional in visible code but easy to overlook when debugging audio issues.
  - `ath_enqueue()` inspects raw HCI command payload to infer sleep state; command format assumptions are embedded.
- Study notes:
  - Compared with AG6xx/AML, this driver’s custom logic is mostly around TX wakeup and one vendor command family, not firmware download.
  - `HCI_UART_SENDING` is deliberately cleared only after wakeup work runs, so TX scheduling depends on that async work item.
