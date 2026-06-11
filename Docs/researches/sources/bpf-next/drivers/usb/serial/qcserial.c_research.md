# Research: sources/bpf-next/drivers/usb/serial/qcserial.c

Source group: `group-003456-010c84fa6dc0`
Grouped report: `Docs/researches/groups/group-003456-010c84fa6dc0_research.md`

## `sources/bpf-next/drivers/usb/serial/qcserial.c`
Purpose: Qualcomm modem serial driver for Gobi-class devices, Sierra Wireless Qualcomm-based modules, and some Huawei layouts. It mostly delegates I/O to `usb_wwan` but adds topology-aware probe logic to claim only the serial-relevant interfaces.

Important symbols/configuration: `enum qcserial_layouts` categorizes supported USB compositions (`G1K`, `G2K`, `SWI`, `HWI`), and `DEVICE_G1K/DEVICE_SWI/DEVICE_HWI` macros annotate `id_table[]` entries with layout metadata via `driver_info`. `qcprobe()` is the core: it validates vendor-specific interfaces, inspects interface count and number, handles special cases like Quectel EC20 via `handle_quectel_ec20()`, selects alternate settings, rejects QMI/network functions, and stores a `sendsetup` boolean in serial private data. `qc_attach()` converts that boolean into a `usb_wwan_intf_private` with `use_send_setup` when needed.

Dependencies: `usb-wwan.h`, USB serial core, tty headers, and slab allocation. Runtime data-path behavior is provided by `usb_wwan_open/close/write/...` and port probe/remove helpers.

Integration role: this driver is a composition-aware frontend for Qualcomm-family composite USB devices. It decides which interfaces are DM/DIAG, modem, GPS/NMEA, or QMI/net, and then hands accepted serial functions to the generic WWAN serial backend.

Risks: the probe path is built around hardcoded interface layouts and alternate-setting expectations, so unsupported firmware compositions can lead to `-ENODEV` or wrong interface claims. `driver_info` layout tagging is essential; a wrong tag changes the interpretation of interface numbering. The `usb_set_serial_data()` slot is reused across `qcprobe()` and `qc_attach()`, first for a boolean and then for an allocated private struct, so ordering assumptions matter.

Study notes: focus on `qcprobe()` first. The file’s main value is not transport logic but interface-selection policy: it prevents the serial driver from binding QMI/network functions while still exposing DM/DIAG, modem, and GPS serial ports where applicable.
