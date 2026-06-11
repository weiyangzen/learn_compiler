# Research: sources/bpf-next/drivers/usb/serial/spcp8x5.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/spcp8x5.c`
- Purpose: single-port SPCP8x5 USB-to-serial adapter driver using vendor requests for line control, UART format, and optional work-mode changes.
- Important symbols: `spcp8x5_private` stores per-port quirks and cached `line_control`; quirks come from `id_table[].driver_info` and disable modem-status or work-mode requests on broken variants.
- Configuration/protocol: `spcp8x5_set_termios()` maps standard tty settings to device-specific baud/data/parity/stop-bit codes and issues `SET_UART_FORMAT`; `spcp8x5_set_ctrl_line()` drives DTR/RTS through `SET_UART_STATUS`.
- Dependencies/integration: mostly standalone but uses `usb_serial_generic_open()` once device-specific init is complete. `probe()` stashes the matched `usb_device_id` so `port_probe()` can consume the quirk bits.
- Risks: unsupported baud rates log “using 9600” but leave the baud selector at its zero-initialized value, which does not obviously encode 9600. Devices with `SPCP825_QUIRK_NO_UART_STATUS` lose modem-status and carrier semantics entirely.
- Study notes: useful example of a minimal vendor-request serial driver with cached modem-control state and no custom read parser.
