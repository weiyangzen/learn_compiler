# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_uart.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_uart.c`
- Purpose: serdev-based ChromeOS EC transport over UART. It plugs a `cros_ec_device` into the common EC core and implements packet transfer via `pkt_xfer`.
- Important symbols: `EC_MSG_DEADLINE_MS` bounds response wait time; `response_info` tracks in-flight RX state; `cros_ec_uart_rx_bytes()` accumulates fragmented UART callbacks and derives expected packet length from `struct ec_host_response`; `cros_ec_uart_pkt_xfer()` sends, waits, validates checksum, and copies payload into `ec_msg->data`.
- Dependencies/config: ACPI is effectively required in probe flow because `cros_ec_uart_acpi_probe()` populates baud/flowcontrol/IRQ from serial-bus and GPIO resources. Uses serdev, `cros_ec_prepare_tx()`, `cros_ec_register()`, and PM helpers from the Chrome EC core.
- Integration role: transport adapter between UART-attached EC hardware and higher-level Chrome EC protocol users. `receive_buf` is the only RX hook; probe registers OF and ACPI match tables.
- Risks: single shared `response_info` means one in-flight command model only; timeout/partial-callback behavior is subtle; RX “out of band” bytes are dropped once `resp->data` is nulled; length is trusted from header before checksum validation, so oversize handling relies on `max_size` guard.
- Study notes: follow the send path `cros_ec_prepare_tx()` -> `serdev_device_write_buf()` -> wait queue -> checksum/result handling, and the ACPI resource path for serial configuration.
