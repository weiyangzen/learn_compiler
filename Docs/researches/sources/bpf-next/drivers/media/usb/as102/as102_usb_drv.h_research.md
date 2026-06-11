# Research: sources/bpf-next/drivers/media/usb/as102/as102_usb_drv.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as102_usb_drv.h`
- Purpose: AS102 USB-specific constants and token layout.
- Important symbols: USB vendor request IDs `AS102_USB_DEVICE_TX_CTRL_CMD` / `RX_CTRL_CMD`, supported VID/PID/name constants, `as102_urb_stream_irq()` prototype, and `struct as10x_usb_token_cmd_t`.
- Dependencies/integration: included by core driver headers and USB implementation; supplies the device-ID metadata used in probe.
- Risks/study notes: the comment explicitly says the device-name table must match the USB ID table cardinality; probe checks this at runtime.
