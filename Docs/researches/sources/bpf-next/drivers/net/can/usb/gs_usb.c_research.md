# Research: sources/bpf-next/drivers/net/can/usb/gs_usb.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/gs_usb.c`
- Purpose: SocketCAN USB driver for Geschwister Schneider / candleLight-compatible adapters, including CAN FD, hardware timestamps, LED identify, termination control, and some firmware quirks.
- Important protocol surface: many `__packed` USB ABI structs (`gs_host_config`, `gs_device_config`, `gs_device_bittiming`, `gs_host_frame`, timestamped/quirk variants). `gs_host_frame` is the core RX/TX wire format; `echo_id == GS_HOST_FRAME_ECHO_ID_RX` distinguishes received frames from TX acks.
- Important symbols: `gs_can` is per-channel state, `gs_usb` is shared USB device state, `GS_MAX_TX_URBS`/`GS_MAX_RX_URBS` cap queue depth, `GS_CAN_FEATURE_*` gates capabilities, and `GS_CAN_FEATURE_QUIRK_BREQ_CANTACT_PRO` / `REQ_USB_QUIRK_LPC546XX` patch around firmware-specific incompatibilities.
- Integration role: binds USB IDs in `gs_usb_table`, allocates one `net_device` per channel in `gs_make_candev()`, uses `can_rx_offload`, USB control messages for configuration, bulk URBs for data, and Linux CAN helpers for echo handling, bus state, termination, and hwtstamp plumbing.
- Timestamp path: `gs_usb_timestamp_init()` wires a 32-bit 1 MHz device counter into `cyclecounter`/`timecounter`; delayed work periodically reads the counter to bridge overflow. RX/TX timestamps are attached through `can_rx_offload_*_timestamp()`.
- Risks/study notes: wire endianness is mixed by firmware family and normalized in the driver; RX parsing depends on correct minimum-length calculation across classic/FD/timestamped variants; queue correctness relies on `tx_context[].echo_id` sentinel discipline and matching echo IDs from firmware; `active_channels` gates shared RX URBs and timestamp worker, so multi-channel open/close ordering matters.
