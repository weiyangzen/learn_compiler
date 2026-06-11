# Research: sources/bpf-next/drivers/usb/serial/garmin_gps.c

Source group: `group-003452-a7bcce2aae51`
Grouped report: `Docs/researches/groups/group-003452-a7bcce2aae51_research.md`

## `sources/bpf-next/drivers/usb/serial/garmin_gps.c`
- Purpose: USB-serial driver for Garmin GPS devices, with two host-facing modes: `MODE_NATIVE` (Garmin USB packets over tty) and `MODE_GARMIN_SERIAL` (Garmin serial framing with DLE/ETX escaping and ACK/NAK handshakes).
- Important symbols/configuration: module parameter `initial_mode`; `struct garmin_data` for per-port state; `struct garmin_packet` for queued inbound packets; state constants such as `STATE_ACTIVE`, `STATE_GSP_WAIT_DATA`, `STATE_RESET`; flag bits like `FLAGS_QUEUING`, `FLAGS_THROTTLED`, `FLAGS_DROP_DATA`; private control layer `GARMIN_LAYERID_PRIVATE` with `PRIV_PKTID_*`.
- Dependencies: Linux USB serial core, tty flip-buffer APIs, URBs, timers, anchors, spinlocks. It registers a single-device table entry for `USB_DEVICE(0x091E, 3)`.
- Integration role: translates between Garmin’s application-layer USB packets and a tty stream, including session startup (`garmin_init_session`), interrupt-driven “bulk data available” signaling, bulk I/O, and a private in-band control protocol for mode changes, status, and device reset.
- Risks: heavy state/flag interaction across callbacks and tty paths makes races plausible; some state writes are unlocked. `EINVPKT` is a driver-private numeric code (`1000`) rather than a standard errno. `gsp_receive()`/`gsp_send()` assume strict packet framing and small payload limits (`<=255` data bytes in serial mode). `garmin_write_bulk()` clears `FLAGS_DROP_DATA` before every outbound bulk submission, which is subtle when abort semantics are in flight.
- Study notes: the key split is “native packet passthrough” vs “serial framing conversion.” Read paths queue application packets when throttled or when serial-mode postprocessing is required; write completion in serial mode triggers `gsp_send_ack()`. The private layer is not an ioctl path; it is injected as specially formatted writes.
