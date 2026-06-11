# Research: sources/bpf-next/drivers/usb/serial/io_ti.c

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/io_ti.c`
- Purpose: USB serial driver for TI-based Edgeport/Watchport devices. It handles device identification, firmware download/update, boot-vs-download mode transitions, USB serial port lifecycle, modem-control, line settings, URB callbacks, and a small sysfs control surface.
- Important symbols/configuration:
  - `struct edgeport_serial` stores device-wide state: `product_info`, I2C type, firmware version, port-open count, heartbeat work.
  - `struct edgeport_port` stores per-port state: UART/DMA addresses, shadow MSR/MCR/LSR, timeout, baud, close flag, LSR-event tracking, URB state, write-busy flag.
  - Device mode constants: `TI_MODE_*`; read URB state machine: `EDGE_READ_URB_*`.
  - Firmware support: `edgeport_fw_hdr`, `download_fw()`, `do_boot_mode()`, `do_download_mode()`, `check_fw_sanity()`, `build_i2c_fw_hdr()`.
  - Vendor command helpers: `ti_vread_sync()`, `ti_vsend_sync()`, `read_port_cmd()`, `send_port_cmd()`.
  - Runtime serial ops: `edge_open()`, `edge_close()`, `edge_write()`, `edge_send()`, `edge_set_termios()`, `edge_tiocmget/set()`, `edge_break()`.
  - Heartbeat workaround: `FW_HEARTBEAT_VERSION_CUTOFF`, `FW_HEARTBEAT_SECS`, `edge_heartbeat_work()`.
  - Tunables: module params `ignore_cpu_rev` and `default_uart_mode`; firmware blob `edgeport/down3.bin`.
- Dependencies:
  - USB serial core (`struct usb_serial_driver`, URBs, endpoint discovery, tty integration).
  - TI/ION protocol definitions from `io_ti.h`, I2C/image/product layout from `io_usbvend.h`, UART/LSR definitions from `io_16654.h`.
  - Kernel firmware loader via `request_firmware()`.
- Integration role:
  - Binds two driver variants (`edgeport_1port_device`, `edgeport_2port_device`) sharing the same implementation but different `num_ports`/ID tables.
  - Sits between tty core and device-specific vendor control/bulk protocol.
  - Firmware state decides whether ports are registered immediately or the device stays in transitional boot/download handling (`edge_startup()` may return `1` to bind without registering ports).
- Risks:
  - `config_boot_dev()` is a stub returning success, so boot-mode setup is intentionally incomplete or reliant on existing firmware behavior.
  - Heavy manual state handling around concurrent read/write URBs, `close_pending`, and `num_ports_open`; races are possible if assumptions drift.
  - Firmware/I2C update logic intentionally returns errors after reset/re-enumeration paths; callers must treat these as expected transitions.
  - Port addressing only handles port numbers `0` and `1`; larger products are expected to enumerate as multiple 2-port functions.
  - Some global behavior is policy-like rather than per-device, e.g. heartbeat enabled only for specific product IDs and firmware cutoff.
- Study notes:
  - Read this file in three passes: firmware path, port runtime path, then heartbeat/sysfs/power-management.
  - The key split is control endpoint vendor commands for config/memory access vs bulk endpoints for data and firmware download.
  - `handle_new_lsr()` and `edge_bulk_in_callback()` together show how error/status bytes are coupled to received data.
