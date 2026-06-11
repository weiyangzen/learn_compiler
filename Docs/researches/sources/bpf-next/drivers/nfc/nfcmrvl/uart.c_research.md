# Research: sources/bpf-next/drivers/nfc/nfcmrvl/uart.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/uart.c`
- Purpose: UART transport integration through the generic `nci_uart` framework.
- Important symbols: module params `hci_muxed`, `flow_control`, `break_control`; `uart_ops`; DT parser `nfcmrvl_uart_parse_dt()`; and NCI-UART callbacks `nfcmrvl_nci_uart_*`.
- Dependencies: `nci_uart`, tty break control, DT child-node lookup, and the common Marvell core.
- Integration role: creates/registers the Marvell NCI device when the UART line discipline opens, updates baud/flow control from firmware config, and optionally toggles BREAK around transmissions for power management.
- Risks: open/close are no-ops at the transport layer. DT parsing looks for a specific compatible child node beneath the serial parent, so nonmatching layouts fall back to module params. BREAK control is skipped during firmware download and depends on `tty->ops->break_ctl`.
- Study notes: `nci_uart_set_config()` is fed `le32_to_cpu(config->baudrate)`, which shows the firmware blob stores UART speed little-endian.
