# Research: sources/bpf-next/drivers/net/can/usb/esd_usb.c

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/esd_usb.c`
- Purpose: Driver for esd CAN-USB/2, CAN-USB/Micro, and CAN-USB/3 adapters, including classical CAN and CAN FD support for CAN-USB/3.
- Important symbols/config: command IDs `ESD_USB_CMD_*`, frame flags in DLC/id fields (`ESD_USB_FD`, `ESD_USB_EXTID`, `ESD_USB_EVENT`), per-product clocks, multi-net support via `ESD_USB_MAX_NETS`, and protocol structs unified in `union esd_usb_msg`.
- Dependencies: USB bulk I/O for both synchronous setup (`usb_bulk_msg`) and asynchronous TX/RX URBs, SocketCAN state/error helpers, and per-interface sysfs attributes (`firmware`, `hardware`, `nets`).
- Integration role: `probe()` discovers endpoints, queries firmware VERSION, records `net_count`, exposes sysfs metadata, then registers one CAN netdev per advertised channel. RX bulk callback multiplexes RX frames and TX-done events by `msg->hdr.cmd`; open/start enables ID filters and shared RX URBs; per-net TX queues use opaque `hnd` values to match completions.
- Risks: `probe()` ignores return values from `esd_usb_probe_one_net()` inside the loop, so partial per-channel registration failures are possible without aborting the whole device probe; shared RX URBs and per-net TX anchors require careful teardown ordering; `txdone.hnd & (MAX_TX_URBS - 1)` assumes the returned handle always matches the driver’s indexing scheme.
- Study notes: compare `esd_usb_2_set_bittiming()` vs `esd_usb_3_set_bittiming()` for protocol evolution; `esd_usb_rx_event()` is the main error/state translation path and also caches berr counters for `do_get_berr_counter`.
