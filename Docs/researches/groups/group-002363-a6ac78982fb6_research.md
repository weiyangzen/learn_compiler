## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb.c`
- **Purpose:** Device-specific backend for the original single-channel PEAK PCAN-USB. It translates between Linux CAN/netdev operations and this adapter’s bulk-command/bulk-data USB protocol.
- **Important symbols/config:** Endpoint IDs (`PCAN_USB_EP_*`), command layout/IDs (`PCAN_USB_CMD_*`), timestamp conversion constants (`PCAN_USB_TS_*`), error/status bits, `struct pcan_usb`, `struct pcan_usb_msg_context`, and the exported adapter descriptor `pcan_usb`.
- **Key logic:** `pcan_usb_send_cmd()` / `pcan_usb_wait_rsp()` do synchronous command traffic; `pcan_usb_set_bittiming()` packs SJA1000-style BTR0/BTR1; `pcan_usb_decode_*()` parses mixed USB record streams into CAN frames, error frames, bus-state updates, and timestamp sync; `pcan_usb_encode_msg()` builds outbound USB CAN records.
- **Dependencies/integration:** Sits under the generic `peak_usb_core` layer via callback hooks in `const struct peak_usb_adapter pcan_usb`; uses CAN core helpers (`alloc_can_skb`, `alloc_can_err_skb`, `can_change_state`, `can_bus_off`) and shared timestamp helpers from `pcan_usb_core.c`.
- **Risks:** Parsing is pointer-arithmetic heavy and correctness depends on repeated bounds checks; error-state handling depends on cached `bec` values from separate bus-event packets; channel ID getter returns only `args[0]` despite `u32` API; restart is split across async URB + timer, so ordering bugs would be subtle.
- **Study notes:** The protocol multiplexes data frames and “internal” records in the same buffer; only the first record timestamp in a packet is 16-bit, later ones can be 8-bit deltas.

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_core.c`
- **Purpose:** Common PEAK USB CAN framework: USB driver registration, candev lifecycle, URB management, shared timestamp reconstruction, shared ethtool/sysfs support, and adapter dispatch.
- **Important symbols/config:** `peak_usb_table`, sysfs attribute `peak_usb/can_channel_id`, timestamp helpers (`peak_usb_init_time_ref`, `peak_usb_set_ts_now`, `peak_usb_get_ts_time`), `peak_usb_ndo_start_xmit()`, `peak_usb_start()`, `peak_usb_create_dev()`, and module init/exit.
- **Key logic:** `peak_usb_create_dev()` allocates and wires a `candev` from a `peak_usb_adapter`; open/close paths allocate/submit/kill RX/TX URBs; TX path uses echo SKBs and anchored URBs; restart support can fall back to adapter-specific async restart commands.
- **Dependencies/integration:** Depends on `pcan_usb_core.h`’s adapter vtable and private structs; binds multiple product families (`pcan_usb`, `pcan_usb_pro`, `pcan_usb_fd`, `pcan_usb_pro_fd`, `pcan_usb_chip`, `pcan_usb_x6`) into one USB driver.
- **Risks:** Shared core assumes adapter callbacks are coherent; sibling-device chaining on one USB interface (`prev_siblings`/`next_siblings`) makes teardown/order correctness important; timestamp math handles wrap and long uptime explicitly, but it is nontrivial and easy to regress.
- **Study notes:** EEPROM ethtool ops are repurposed as “CAN channel ID” read/write, with endian normalization so userspace sees stable byte order across host architectures.

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_core.h`
- **Purpose:** Public internal header for the PEAK USB driver family. It defines device IDs, shared structs, adapter callback ABI, and shared helper prototypes.
- **Important symbols/config:** Product IDs, `PCAN_USB_MAX_RX_URBS`, `PCAN_USB_MAX_TX_URBS`, `PCAN_USB_MAX_CHANNEL`, `PCAN_USB_MAX_CMD_LEN`; `struct peak_usb_adapter`, `struct peak_time_ref`, `struct peak_tx_urb_context`, `struct peak_usb_device`.
- **Dependencies/integration:** This is the contract between the generic core and each device-specific backend. Each backend exports a `const struct peak_usb_adapter` and fills the callback table plus endpoint/buffer/timestamp metadata.
- **Risks:** `peak_usb_adapter` is effectively an internal ABI: field semantics must stay aligned across all family drivers. `ep_msg_out` is sized for `PCAN_USB_MAX_CHANNEL == 2`, so wider multi-channel hardware would need header changes.
- **Study notes:** `peak_usb_device` embeds `struct can_priv` first, matching common SocketCAN allocation patterns; state flags distinguish physical connection from started/open state.

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_fd.c`
- **Purpose:** Backend for newer PEAK FD-capable devices (`PCAN-USB FD`, `PCAN-USB Pro FD`, `PCAN-Chip USB`, `PCAN-USB X6`) using the uCAN/PUCAN message format and larger USB command/data buffers.
- **Important symbols/config:** Firmware info struct `pcan_ufd_fw_info`, shared-interface state `struct pcan_usb_fd_if`, per-channel state `struct pcan_usb_fd_device`, extended commands (`PCAN_UFD_CMD_*`), calibration/overrun message types, clock table `pcan_usb_fd_clk_freq[]`, and exported adapter descriptors.
- **Key logic:** `pcan_usb_fd_send_cmd()` streams command collections, including low-speed packet splitting; `pcan_usb_fd_build_restart_cmd()` composes multi-command restart sequences; decode path handles CAN/CAN FD RX, status, error, calibration timestamps, and overruns; encode path emits `struct pucan_tx_msg`.
- **Dependencies/integration:** Builds on `peak_usb_core` plus `pcan_usb_pro.h`; uses `linux/can/dev/peak_canfd.h` types/macros for the PUCAN protocol. Shared `usb_if` state coordinates timestamps and open-count across sibling channels.
- **Risks:** First channel owns shared allocations and later siblings borrow pointers, so sibling lifetime rules matter; clock-domain selection assumes adapter clock matches a fixed table; decode path trusts embedded record sizes/types from device firmware.
- **Study notes:** FD and non-FD paths share one encoder; CAN FD support is detected from SKB type, while ISO/non-ISO mode is negotiated from firmware major version.

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_pro.c`
- **Purpose:** Backend for the older multi-channel PCAN-USB Pro family, using a record-based proprietary message format distinct from both classic PCAN-USB and FD/uCAN devices.
- **Important symbols/config:** `struct pcan_usb_pro_interface`, `struct pcan_usb_pro_device`, `struct pcan_usb_pro_msg`, record size table `pcan_usb_pro_sizeof_rec[]`, command helpers (`pcan_msg_*`, `pcan_usb_pro_send_cmd`, `pcan_usb_pro_wait_rsp`), and exported adapter `pcan_usb_pro`.
- **Key logic:** Builds command packets as record lists in a shared buffer; supports synchronous vendor requests, synchronous bulk command/response exchange, timestamp enabling, bitrate caching before bus-on, RX decode for CAN/error/timestamp records, and async restart via bulk URB.
- **Dependencies/integration:** Uses definitions from `pcan_usb_pro.h` and plugs into the generic `peak_usb_core` adapter interface. Shared interface state manages a common timestamp base and open count across two channels.
- **Risks:** Variable record construction uses varargs and manual layout, which is compact but brittle; response matching in `pcan_usb_pro_wait_rsp()` tolerates unwanted records and retries only a small fixed number of times; error-state transitions are partly open-coded instead of using `can_change_state()`.
- **Study notes:** `cached_ccbt` is important: bus-on reuses the last programmed controller timing, so bitrate must be set before activation.

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_pro.h`
- **Purpose:** Protocol/header definitions for PCAN-USB Pro and reused pieces for FD-family control/endpoint layout.
- **Important symbols/config:** Vendor request IDs (`PCAN_USBPRO_REQ_*`), endpoint numbers (`PCAN_USBPRO_EP_*`), firmware/bootloader info structs, record type IDs (`PCAN_USBPRO_*`), packed wire structs for command/RX/TX/status/timestamp records, and `union pcan_usb_pro_rec`.
- **Dependencies/integration:** Consumed by both `pcan_usb_pro.c` and `pcan_usb_fd.c`. The packed structs are the wire-format ABI between driver and device firmware.
- **Risks:** Record IDs map into fixed-size decoding tables in `pcan_usb_pro.c`; adding new firmware record types requires coordinated table updates or they become “unsupported/unhandled.”
- **Study notes:** The RX/TX record families encode DLC via the record type (`MSG8/4/0`) plus `len` fields; status records carry both a state bitmask and packed error counters in `err_frm`.

## `sources/bpf-next/drivers/net/can/usb/ucan.c`
- **Purpose:** Independent driver for Theobroma Systems UCAN protocol v3 devices. It is not part of PEAK; it implements its own control protocol, USB framing, and TX-completion model.
- **Important symbols/config:** Protocol version gates (`UCAN_PROTOCOL_VERSION_MIN/MAX`), control commands (`UCAN_COMMAND_*`), mode bits (`UCAN_MODE_*`), message structs (`ucan_message_in/out`, `ucan_can_msg`), `struct ucan_priv`, and URB/context management helpers.
- **Key logic:** Probe validates interface shape, protocol version, and device info before allocating a `candev`; open allocates TX context slots and all RX URBs, starts the device via control transfer, and submits RX URBs; TX path allocates a per-frame URB and tracks echo slots until an explicit device TX-complete message arrives.
- **Dependencies/integration:** Uses standard SocketCAN helpers plus USB control/bulk APIs. Device capability discovery populates `struct can_bittiming_const` at runtime from firmware-reported limits.
- **Risks:** TX queue flow control depends on device-reported `tx_fifo` and explicit completion messages; malformed completion echo IDs are handled, but protocol/firmware bugs here directly affect queue recovery. RX parsing relies on 4-byte alignment rules in device framing.
- **Study notes:** Error reporting is device-generated as CAN error frames on the IN endpoint; the driver optionally suppresses non-state-changing error frames when berr reporting is disabled in `ctrlmode`.

## `sources/bpf-next/drivers/net/can/usb/usb_8dev.c`
- **Purpose:** Driver for the “8 devices” USB2CAN converter, with separate bulk endpoints for command and data and a fixed-size binary frame format.
- **Important symbols/config:** Endpoint enum `usb_8dev_endpoint`, command enum `usb_8dev_cmd`, frame structs (`usb_8dev_tx_msg`, `usb_8dev_rx_msg`, `usb_8dev_cmd_msg`), private state `struct usb_8dev_priv`, and constants for device status/error codes.
- **Key logic:** Synchronous command path is mutex-protected and validates fixed start/end markers; open command pushes manual bittiming and mode flags; RX path decodes either CAN frames or device error/status frames into SocketCAN SKBs; TX path uses preindexed echo contexts and USB bulk URBs.
- **Dependencies/integration:** Standard USB CAN netdev implementation with SocketCAN error-frame reporting and `can_berr_counter` support. Probe also validates the USB product string, not just VID/PID.
- **Risks:** RX path assumes packets are concatenated fixed-size `usb_8dev_rx_msg` records; write-complete callback increments TX packet counters even when `urb->status` is nonzero; command responses are rigidly checked (`num_bytes_read == 16`, markers, `opt1 == 0`), so minor firmware variation would fail hard.
- **Study notes:** One-shot mode is implemented by setting `USB_8DEV_DISABLE_AUTO_RESTRANS`; status/error frames also refresh cached TX/RX error counters used by `ndo_get_berr_counter`.

## `sources/bpf-next/drivers/net/can/vcan.c`
- **Purpose:** Pure virtual CAN network interface with no hardware transport. It exists for local testing and supports CAN, CAN FD, and CAN XL MTUs.
- **Important symbols/config:** Module param `echo`, TX path `vcan_tx()`, RX helper `vcan_rx()`, capability updater `vcan_set_cap_info()`, MTU change handler, and rtnetlink link registration via `vcan_link_ops`.
- **Dependencies/integration:** Integrates with the CAN networking stack as an rtnl link type (`kind = "vcan"`), using `can_ml_priv` and common SKB helpers (`can_skb_get_data_len`, `can_create_echo_skb`).
- **Risks:** There is intentionally no hardware timing/state model, so it cannot validate controller-like behavior. Driver-level echo changes semantics and stats, but only for testing.
- **Study notes:** Default MTU is `CANXL_MTU`, then `vcan_set_cap_info()` derives advertised capabilities (`CAN_CAP_CC/FD/XL`) from the current MTU.

## `sources/bpf-next/drivers/net/can/vxcan.c`
- **Purpose:** Virtual CAN tunnel pair for cross-namespace communication, analogous to `veth` but for CAN sockets and CAN-family MTUs.
- **Important symbols/config:** `struct vxcan_priv { peer; }`, `vxcan_xmit()`, peer lifecycle helpers (`vxcan_open/close/get_iflink`), MTU/capability handling, and rtnetlink link operations (`vxcan_link_ops`, `vxcan_newlink`, `vxcan_dellink`).
- **Dependencies/integration:** Uses rtnetlink pair creation APIs and CAN SKB extension support. `vxcan_xmit()` clones the SKB, resets `can_gw_hops` in a copied `SKB_EXT_CAN`, and injects into the peer namespace via `netif_rx()`.
- **Risks:** Correctness depends on peer pointer lifetime under RCU and paired unregister ordering; failed SKB extension duplication drops the frame silently except for stats effects. No hardware state exists, so carrier only reflects peer link state.
- **Study notes:** Like `vcan`, capability flags are derived from MTU. Unlike `vcan`, traffic crosses namespaces by delivering to the paired device and updating both source TX and peer RX statistics.
