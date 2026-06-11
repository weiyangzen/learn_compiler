## `sources/bpf-next/drivers/net/can/usb/ems_usb.c`
- Purpose: USB SocketCAN driver for EMS CPC-USB/ARM7 hardware built around an SJA1000-like controller; maps proprietary CPC USB messages to `net_device`/CAN core operations.
- Important symbols/config: CPC message/command IDs (`CPC_MSG_TYPE_*`, `CPC_CMD_TYPE_*`), SJA1000 status/ECC bits, `EMS_USB_ARM7_CLOCK`, queue thresholds `CPC_TX_QUEUE_TRIGGER_LOW/HIGH`, packed wire struct `struct ems_cpc_msg`, and device state container `struct ems_usb`.
- Dependencies: Linux USB core (`urb`, anchors, bulk/int pipes), SocketCAN helpers (`alloc_can_skb`, `alloc_can_err_skb`, `can_put_echo_skb`, `can_bus_off`, `open_candev`), and ethtool timestamp info.
- Integration role: `probe()` allocates a CAN netdev, seeds `active_params` via `init_params_sja1000()`, sends initial controller params, then registers the candev. RX bulk URBs parse one USB packet into multiple CPC messages; TX path builds one CPC CAN message per URB and uses echo indices to complete loopback accounting.
- Risks: message length semantics are subtle (`msg->length` is payload length but `ems_usb_control_cmd()` sets it to `CPC_MSG_HEADER_LEN + 1`, unlike most callers); `ems_usb_read_bulk_callback()` trusts `msg->length` while walking the buffer; open/start error paths can leave partially submitted URBs until later teardown; state handling in `ems_usb_rx_err()` maps non-busoff/non-warning state to `ERROR_ACTIVE` while incrementing `error_passive`, which is worth re-reading.
- Study notes: follow the lifecycle `probe -> ems_usb_open -> ems_usb_start -> RX/TX callbacks -> close/disconnect`; pay attention to `active_params` as the persistent controller-config template reused for mode and bittiming updates.

## `sources/bpf-next/drivers/net/can/usb/esd_usb.c`
- Purpose: Driver for esd CAN-USB/2, CAN-USB/Micro, and CAN-USB/3 adapters, including classical CAN and CAN FD support for CAN-USB/3.
- Important symbols/config: command IDs `ESD_USB_CMD_*`, frame flags in DLC/id fields (`ESD_USB_FD`, `ESD_USB_EXTID`, `ESD_USB_EVENT`), per-product clocks, multi-net support via `ESD_USB_MAX_NETS`, and protocol structs unified in `union esd_usb_msg`.
- Dependencies: USB bulk I/O for both synchronous setup (`usb_bulk_msg`) and asynchronous TX/RX URBs, SocketCAN state/error helpers, and per-interface sysfs attributes (`firmware`, `hardware`, `nets`).
- Integration role: `probe()` discovers endpoints, queries firmware VERSION, records `net_count`, exposes sysfs metadata, then registers one CAN netdev per advertised channel. RX bulk callback multiplexes RX frames and TX-done events by `msg->hdr.cmd`; open/start enables ID filters and shared RX URBs; per-net TX queues use opaque `hnd` values to match completions.
- Risks: `probe()` ignores return values from `esd_usb_probe_one_net()` inside the loop, so partial per-channel registration failures are possible without aborting the whole device probe; shared RX URBs and per-net TX anchors require careful teardown ordering; `txdone.hnd & (MAX_TX_URBS - 1)` assumes the returned handle always matches the driver’s indexing scheme.
- Study notes: compare `esd_usb_2_set_bittiming()` vs `esd_usb_3_set_bittiming()` for protocol evolution; `esd_usb_rx_event()` is the main error/state translation path and also caches berr counters for `do_get_berr_counter`.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/Makefile`
- Purpose: Kbuild aggregation point for the ETAS ES58X driver.
- Important symbols/config: `obj-$(CONFIG_CAN_ETAS_ES58X) += etas_es58x.o` and composite object list `es58x_core.o es58x_devlink.o es581_4.o es58x_fd.o`.
- Dependencies: ties build output to `CONFIG_CAN_ETAS_ES58X`; object composition shows one shared core plus model-specific protocol backends and devlink reporting.
- Integration role: clarifies architecture split: transport/core logic in `es58x_core.c`, product metadata in `es58x_devlink.c`, classical ES581.4 protocol in `es581_4.c`, FD-family protocol in `es58x_fd.c`.
- Risks: none in logic, but the object list is ABI-relevant because it determines which protocol backends are linked into the module.
- Study notes: read this first to understand that `etas_es58x.o` is intentionally multi-variant rather than one file per USB product.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es581_4.c`
- Purpose: ES581.4-specific protocol adapter layered on the shared ES58X core.
- Important symbols/config: variable-size message length macro `es581_4_sizeof_rx_tx_msg`, protocol dispatch in `es581_4_handle_urb_cmd()`, per-command handlers (`*_rx_can_msg`, `*_echo_msg`, `*_tx_ack_msg`), and exported tables `es581_4_param` / `es581_4_ops`.
- Dependencies: heavy reuse of core helpers from `es58x_core.h` for channel lookup, message length validation, echo completion, RX/error delivery, timestamp sync, and generic command-return handling.
- Integration role: decodes ES581.4 URB payloads into core-neutral events and encodes outgoing control/TX messages. `es581_4_enable_channel()` sends a bit-timing config first, then an enable command; TX bulk path only supports classical CAN and fills the shared `priv->tx_urb` buffer.
- Risks: no CAN FD support by design (`tx_can_msg()` returns `-EMSGSIZE` for CAN FD skbs); echo recovery is index-sensitive and treats duplicates/jumps as warnings or `-EBADMSG`; bulk RX assumes all elements in a batch share the same `channel_no`.
- Study notes: this file is best read alongside `es581_4.h`; `es581_4_param` documents empirical queue sizing decisions and explains why FIFO depth is capped well below device capability.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es581_4.h`
- Purpose: ES581.4 on-wire protocol definition header.
- Important symbols/config: channel numbering offset `ES581_4_CHANNEL_IDX_OFFSET = 1`, bulk limits (`TX/RX/ECHO_BULK_MAX`), command enums, message structs for config/TX/RX/error/event/ack, and packed `struct es581_4_urb_cmd` with flexible `raw_msg`.
- Dependencies: used by both `es581_4.c` and the generic core through `union es58x_urb_cmd`; relies on common macros from `es58x_core.h` for URB size calculations.
- Integration role: provides the ABI contract for ES581.4 traffic, including CRC placement and how variable-length CAN payload arrays are embedded inside bulk messages.
- Risks: multiple message formats are variable-length despite using fixed struct declarations, so callers must respect helper macros rather than `sizeof`; channel numbers are 1-based here, unlike FD-family 0-based numbering.
- Study notes: the header comments are useful protocol documentation, especially around CRC handling and why some bulk buffers are typed as raw `u8[]` instead of arrays of structs.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_core.c`
- Purpose: Shared transport/core logic for ETAS ES58X devices: USB probe/disconnect, URB framing, CRC, queueing, timestamp conversion, echo FIFO management, CAN state/error handling, and netdev lifecycle.
- Important symbols/config: USB ID table for ES581.4/ES582.1/ES584.1, CRC helpers (`es58x_calculate_crc`, `es58x_check_crc`), timestamp sync (`es58x_rx_timestamp`, `es58x_set_realtime_diff_ns`), echo FIFO helpers, URB split/reassembly logic, and common `net_device_ops`.
- Dependencies: USB anchors and coherent buffers, SocketCAN core APIs, devlink, model-specific `param` and `ops` chosen at probe, and product parsing in `es58x_devlink.c`.
- Integration role: `probe()` selects the backend (`es581_4_*` vs `es58x_fd_*`), allocates a devlink-backed `es58x_device`, registers per-channel candevs, and then all RX/TX traffic flows through backend hooks plus shared state management. The core also implements bulk TX with BQL-aware `xmit_more` batching.
- Risks: URB fragmentation/recovery code is complex and driver-critical; `es58x_split_urb_try_recovery()` deliberately drops bytes searching for a new SOF, which can mask device/transport issues; echo FIFO correctness depends on strict coordination with CAN restart/bus-off paths; timestamp offset assumes the midpoint of request/response latency is good enough.
- Study notes: this is the architectural center of the ETAS driver. Read in order: CRC/framing helpers, echo FIFO rules, error handling, RX URB splitting, TX batching, then probe/open/stop. The comments are unusually detailed and explain many invariants.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_core.h`
- Purpose: Shared API and protocol-neutral declarations for the ETAS ES58X driver family.
- Important symbols/config: global limits (`ES58X_RX_URBS_MAX`, `ES58X_TX_URBS_MAX`), common enums for flags/errors/events/return codes, generic device/channel structs (`es58x_device`, `es58x_priv`, `es58x_parameters`, `es58x_operators`), union `es58x_urb_cmd`, and validation/size macros.
- Dependencies: includes both backend protocol headers (`es581_4.h`, `es58x_fd.h`) and devlink/CAN/USB kernel headers.
- Integration role: establishes the abstraction boundary between the common core and backend-specific encoders/decoders. `es58x_parameters` and `es58x_operators` are effectively the device-family vtable/config object.
- Risks: many helpers are macros relying on array/non-pointer arguments (`es58x_msg_num_element`, `ES58X_SIZEOF_URB_CMD`); misuse would silently break size checks. The flexible-array layout means allocation size must come from `es58x_sizeof_es58x_device()`.
- Study notes: this header is the best place to understand invariants: echo FIFO indexing, channel numbering, URB framing, and supported ctrlmodes are all documented here.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_devlink.c`
- Purpose: Parses vendor product-info strings and exposes firmware/bootloader/hardware revision plus serial number through devlink info.
- Important symbols/config: descriptor index `ES58X_PROD_INFO_IDX`, parsers `es58x_parse_sw_version()` / `es58x_parse_hw_rev()`, validation helpers, and `es58x_devlink_info_get()`.
- Dependencies: USB string retrieval via `usb_cache_string()`, C string parsing helpers, and devlink info reporting APIs.
- Integration role: called from `es58x_probe()` through `es58x_parse_product_info()`, then queried later via devlink. Parsing failure is intentionally non-fatal and leaves sentinel invalid values.
- Risks: parsing depends on vendor string formats and uses heuristic prefix search (`"FW"`, `"BL"`, first `'H'`), so firmware format changes can silently degrade metadata quality without affecting device function.
- Study notes: operationally optional, but useful for understanding how the ETAS driver surfaces hardware identity without custom sysfs files.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_fd.c`
- Purpose: Protocol backend for ETAS ES582.1 and ES584.1 CAN FD devices.
- Important symbols/config: dynamic message-size macro `es58x_fd_sizeof_rx_tx_msg`, command-type selection via `es58x_fd_cmd_type()`, command dispatch in `es58x_fd_handle_urb_cmd()`, bit-timing conversion helper, and exported `es58x_fd_param` / `es58x_fd_ops`.
- Dependencies: shared core helpers for validation, RX/error delivery, echo handling, timestamp sync, and generic command return processing; protocol constants/structs from `es58x_fd.h`.
- Integration role: encodes CAN/CAN FD TX batches, decodes variable-length RX batches, handles compact echo packets, and builds enable-channel configuration messages including FD data timing and optional TDC settings.
- Risks: FD/classical frames cannot be mixed inside one bulk URB, so batching logic in the core relies on this backend’s restrictions; echo packets only carry 8-bit packet indices, so reconstruction depends on the local `tx_tail` high bits; `RX_MSG` parsing walks a raw byte buffer and is sensitive to corrupted `len`/`flags`.
- Study notes: compare with `es581_4.c` to see how the shared core abstracts two very different wire protocols. The comments explain hardware-register-to-functional-value conversions for bit timing.

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_fd.h`
- Purpose: Wire-format definitions for ETAS ES58X FD-family devices.
- Important symbols/config: command type/ID enums, FD ctrlmode bits, tx/rx config and frame structs, fixed-size maxima for bulk transfer, and packed `struct es58x_fd_urb_cmd`.
- Dependencies: consumed by `es58x_fd.c` and shared through `union es58x_urb_cmd` in the core header.
- Integration role: defines the backend ABI for CAN vs CAN FD command types, variable-length TX/RX frame encoding, echo message format, and enable-channel configuration including TDC.
- Risks: the union inside TX/RX frame structs uses `dlc` for classical CAN and `len` for CAN FD, so callers must branch on command type/flags rather than treating fields generically; FD-family channel numbering starts at 0, unlike ES581.4.
- Study notes: `ES58X_FD_CAN_CONF_LEN` vs `ES58X_FD_CANFD_CONF_LEN` is important: the config payload is truncated for classical CAN mode.

## `sources/bpf-next/drivers/net/can/usb/f81604.c`
- Purpose: Driver for Fintek F81604 USB-to-dual-CAN controller exposing two SJA1000-compatible channels.
- Important symbols/config: vendor protocol constants, SJA1000 register map and bitfields, endpoint address arrays per port, packed interrupt/data frame layouts, `struct f81604_port_priv`, and termination control via `F81604_TERMINATOR_REG`.
- Dependencies: vendor USB control messages for register access, USB bulk/int URBs for RX/TX/interrupts, SocketCAN helpers, and SJA1000 register definitions from `linux/can/platform/sja1000.h`.
- Integration role: `probe()` disables termination on both ports, allocates/registers two candevs, and configures per-port ops. Open/start programs SJA1000 registers, sets filters open, clears stale status, registers URBs, then enters normal mode. Bulk RX delivers data frames; interrupt URBs carry state/error/TX completion sideband data.
- Risks: termination is forcibly disabled during probe, which may surprise users until they explicitly re-enable it; TX uses only one echo slot per port, so throughput is intentionally serialized by `netif_stop_queue()`; deferred `clear_reg_work` is required because some status registers clear only on read/write, so teardown ordering matters.
- Study notes: this file is a good example of a USB bridge around a register-style CAN core rather than a message-oriented firmware protocol. Follow `f81604_start()` and the interrupt handler to understand how bus errors are surfaced.
