# Research: sources/bpf-next/drivers/usb/usbip/stub_dev.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/stub_dev.c`
- Purpose: USB device driver that binds to exportable physical USB devices and manages sysfs control for starting/stopping TCP-backed USB/IP sessions.
- Important symbols: sysfs attrs `usbip_status` and `usbip_sockfd`; `stub_shutdown_connection()`, `stub_device_reset()`, and `stub_device_unusable()` implement common event-handler callbacks; `stub_probe()` claims eligible devices by bus ID.
- Dependencies: generic USB device-driver registration, kernel sockets, kernel threads for `stub_rx_loop`/`stub_tx_loop`, busid table helpers from `stub_main.c`, event handling from `usbip_common`.
- Integration role: once a userspace daemon writes a connected socket FD, it creates per-device RX/TX threads, flips `ud.status` to `SDEV_ST_USED`, and thereafter acts as the server-side endpoint for exported URBs.
- Risks: sysfs socket handoff relies on raw file descriptors and synchronous state transitions; disconnect path must coordinate hub-port release, event-handler shutdown, and `stub_device_free()` without racing RX/TX threads.
- Study notes: devices on `vhci_hcd` and USB hubs are explicitly rejected; claiming is done through `usb_hub_claim_port()` so the physical device stops binding to normal function drivers while exported.
