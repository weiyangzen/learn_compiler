# Research: sources/bpf-next/drivers/usb/serial/ftdi_sio.c

Source group: `group-003451-ae1dc89e3aeb`
Grouped report: `Docs/researches/groups/group-003451-ae1dc89e3aeb_research.md`

## `sources/bpf-next/drivers/usb/serial/ftdi_sio.c`
- Purpose: Main FTDI usb-serial driver covering many FTDI-based devices and a large quirk surface, including baud programming, modem control, sysfs knobs, and optional CBUS GPIO exposure.
- Important symbols/configuration: `struct ftdi_private` caches chip type, divisor/baud settings, modem-control state, latency timer, packet size, and optional GPIO state. `enum ftdi_chip_type` drives baud algorithms and feature availability. Visible quirks include JTAG-port exclusion, NDI baud remapping, USB-UIRT and HE-TIRA1 forced serial settings, and special FT2232C/STMCLite interface filtering. The huge `id_table_combined[]` is a major compatibility surface.
- Dependencies: Uses usb-serial generic open/throttle helpers, direct USB control messages for FTDI requests, tty/serial helpers, sysfs device attributes, and optional gpiolib support for CBUS pin control by reading EEPROM configuration.
- Integration role: `ftdi_probe()` attaches a quirk pointer via `usb_set_serial_data()`, `ftdi_port_probe()` allocates port-private state, determines chip type from `bcdDevice`, sets packet size, reads/writes latency, and optionally registers GPIOs. `ftdi_set_termios()` maps Linux termios to FTDI control requests, `ftdi_prepare_write_buffer()` handles the legacy SIO framing difference, and `ftdi_process_read_urb()` strips per-packet FTDI status bytes before feeding the tty core.
- Risks: Behavior is highly device- and revision-dependent. Baud calculation has multiple chip-specific encodings and fallback paths; some devices intentionally force non-obvious baud mappings. There is an explicit `FIXME` around locking for `last_dtr_rts`. The driver mutates broken endpoint descriptors with `wMaxPacketSize == 0`, which is pragmatic but easy to miss during debugging. GPIO support depends on EEPROM layout and can silently expose no usable CBUS pins.
- Study notes: The visible code already shows three layers of specialization: generic FTDI protocol handling, chip-generation detection by `bcdDevice`, and device quirks from `driver_info`. The sysfs `latency_timer` and `event_char` attributes are only conditionally exposed based on chip type.
