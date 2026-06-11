# Research: sources/bpf-next/drivers/usb/serial/metro-usb.c

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/metro-usb.c`

- Purpose: usb-serial driver for Metrologic USB-POS devices, supporting both bidirectional and unidirectional modes with interrupt-in transport and simple modem-control handling.
- Important symbols/configuration: `struct metrousb_private` stores `throttled` and `control_state` under a spinlock. `metrousb_is_unidirectional_mode()` keys off product ID; `metrousb_calc_num_ports()` enforces that unidirectional devices expose an interrupt-out endpoint. UNI mode uses one-byte commands `UNI_CMD_OPEN`/`UNI_CMD_CLOSE`.
- Data path/integration: open clears halt, refills and submits the interrupt-in URB, then sends `UNI_CMD_OPEN` for unidirectional devices via `usb_interrupt_msg()`. RX callback copies all received bytes into the tty flip buffer and resubmits unless the port is marked throttled. Close kills RX and sends `UNI_CMD_CLOSE`.
- Control path: `metrousb_tiocmset()` updates cached DTR/RTS state and calls `metrousb_set_modem_ctrl()`, which sends a vendor control message. The code derives an `mcr` byte but actually passes `control_state` as `wValue`, so the request semantics are a little opaque from the visible code.
- Dependencies: usb-serial interrupt endpoint support, tty flip helpers, and product/endpoint detection through `calc_num_ports`.
- Risks: throttle only sets a flag; it does not immediately kill the URB, so one more packet may arrive. The callback returns early when throttled and skips resubmission, making unthrottle dependent on explicitly resubmitting the URB. `metrousb_set_modem_ctrl()` computes `mcr` but does not send it as payload, which is worth checking against device expectations.
- Study notes: the main design split is between normal interrupt-in data reception and UNI-mode device activation over interrupt-out commands; this file is short enough to trace completely from open to close.
