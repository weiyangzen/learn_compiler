# Research: sources/bpf-next/net/nfc/nci/uart.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nfc/nci/uart.c`
Purpose: TTY line-discipline implementation for NCI-over-UART, plus a registration layer for specific UART-backed NFC chip drivers. Important symbols: `nci_uart_register()/unregister()`, `nci_uart_set_driver()`, `nci_uart_tty_*` callbacks, `nci_uart_default_recv_buf()` for unframed NCI packet assembly, and TX state bits `NCI_UART_SENDING`/`NCI_UART_TX_WAKEUP`. Dependencies/integration: plugs into Linux TTY as `N_NCI`, owns `tty->disc_data`, schedules TX via `write_work`, and delegates device-specific behavior through `nu->ops.{open,close,recv,tx_start,tx_done}`. Risks/study notes: `recv_buf` assumes raw NCI packets with control-header-length-based sizing; partial TX is preserved in `tx_skb`; locking is split between workqueue TX and `rx_lock` for receive assembly, so lifetime around close/cancel paths is the main concurrency area to inspect.
