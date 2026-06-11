## `sources/bpf-next/drivers/usb/serial/keyspan.c`

- Purpose: main usb-serial driver for many Keyspan adapters, including pre-renumeration firmware loaders and post-firmware 1/2/4-port devices. It maps device IDs to per-model endpoint layouts, message formats, baud calculators, and URB callback sets.
- Important symbols/configuration: `struct keyspan_device_details` is the core per-device descriptor; `keyspan_devices[]` binds product IDs to endpoint maps, `msg_format`, and `calculate_baud_rate`. `keyspan_ids_combined`, `keyspan_pre_ids`, `keyspan_{1,2,4}port_ids` drive module matching. `keyspan_serial_private` owns shared status/global-control URBs; `keyspan_port_private` owns per-port data/control URBs and modem/termios state.
- Data path/integration: `keyspan_startup()` selects device details, allocates shared buffers/URBs, and submits status/data URBs. `keyspan_port_probe()` allocates per-port buffers and URBs using `keyspan_setup_urb()`. Open/close/termios/modem operations all funnel through `keyspan_send_setup()`, which dispatches to one of `keyspan_usa{26,28,49,90,67}_send_setup()`. RX/TX parsing is split by Keyspan wire format via `keyspan_callbacks[]`.
- Protocol handling: RX callbacks implement multiple packet layouts: USA26/49/67 use leading status bytes and optional per-byte status pairs, USA28 can flip between two input endpoints, USA49WG multiplexes all four ports onto one global data endpoint, and USA90 switches behavior based on baud (`>57600` uses DMA-like raw format). Baud programming is device-specific through `keyspan_usa19*_calc_baud`, `keyspan_usa28_calc_baud`.
- Dependencies: Linux USB serial core (`usb_serial_driver`, port softint, tty flip helpers), EZ-USB firmware helpers (`ezusb_fx1_ihex_firmware_download`), and the message-layout headers (`keyspan_usa26msg.h`, etc.). ABI-sensitive behavior comes from hard-coded endpoint numbers, buffer sizes, message struct layouts, and firmware filenames.
- Risks: heavy model branching and endpoint flipping make behavior fragile; several comments note missing locking or incomplete handling. `keyspan_write()` and `keyspan_write_room()` inspect URB state without strong synchronization. Some callbacks silently ignore unsupported fields such as break/error nuances. `mdelay()` retries in control submission paths can stall execution. The driver assumes exact message sizes for many status packets.
- Study notes: trace from `usb_serial_driver` tables to `attach`/`port_probe`, then compare one complete family end-to-end, e.g. USA28 or USA90. The most important reading axes are: device-details tables, callback table dispatch, baud calculators, and each `*_send_setup()` builder.

## `sources/bpf-next/drivers/usb/serial/keyspan_pda.c`

- Purpose: usb-serial driver for the Keyspan PDA converter and related Xircom/Entrega variants, with separate pre-firmware and post-firmware drivers.
- Important symbols/configuration: `struct keyspan_pda_private` tracks estimated TX room and `unthrottle_work`. `id_table_combined`, `id_table_std`, and `id_table_fake` separate real devices from firmware-download placeholders. Vendor control requests are numeric and device-specific: `0` set baud, `3` get/set modem pins, `4` break, `6` query write room, `7` request unthrottle notification.
- Data path/integration: RX arrives on `interrupt_in_urb` and is parsed in `keyspan_pda_rx_interrupt()` as either data (`data[0] == 0`) or status/notification (`data[0] == 1`). TX is queued through the usb-serial core `write_fifo`; `keyspan_pda_write_start()` drains the FIFO only when both a write URB and device-side buffer room are available.
- Flow control model: this driver maintains a software estimate of device TX space (`tx_room`) and uses deferred work (`keyspan_pda_request_unthrottle`) to request notification once the device buffer falls below `KEYSPAN_TX_THRESHOLD`. Status interrupt type `2` replenishes room and restarts transmission.
- Dependencies: relies on usb-serial core FIFOs and URB bookkeeping, tty flip helpers, workqueues, and EZ-USB FX1 firmware download helpers. Firmware names are `keyspan_pda/keyspan_pda.fw` and `keyspan_pda/xircom_pgs.fw`.
- Risks: TX room is heuristic, not authoritative; correctness depends on matching device notifications. RX throttle simply kills the interrupt URB, so buffering shifts entirely to device firmware. Most termios options besides baud are documented as unsupported. There is no explicit locking around some control-message sequences beyond `port->lock` for queue/room state.
- Study notes: the key design difference from `keyspan.c` is that this driver uses explicit vendor control messages for baud/modem state and a TX-room protocol rather than multiple per-port bulk/control endpoints.

## `sources/bpf-next/drivers/usb/serial/keyspan_usa26msg.h`

- Purpose: protocol contract for the USA26-style Keyspan firmware message format used by the main driver for control/status struct layout and RX/TX packet interpretation.
- Important symbols/configuration: `struct keyspan_usa26_portControlMessage`, `struct keyspan_usa26_portStatusMessage`, and global control/status/debug structs. Bit definitions like `USA_DATABITS_*`, `STOPBITS_*`, `USA_PARITY_*`, and RX error bits (`RXERROR_*`) are consumed directly by `keyspan.c`.
- Integration role: `keyspan_usa26_send_setup()` fills `keyspan_usa26_portControlMessage`; `usa26_instat_callback()` parses `keyspan_usa26_portStatusMessage`; `usa26_indat_callback()` interprets the documented RX framing rules.
- ABI/tooling relevance: struct field order is wire-format ABI. The driver depends on exact byte layout and on comments describing message semantics that are not expressed in code, such as alternating status/data pairs in RX error mode.
- Risks: header comments show merged semantics between older device families, so some field names encode dual meanings. Several behaviors are comment-only, which makes misuse easy if structs are changed without re-reading the protocol notes.
- Study notes: read this header together with `keyspan_usa26_send_setup()` and `usa26_indat_callback()`; the driver implementation follows the comment prose closely.

## `sources/bpf-next/drivers/usb/serial/keyspan_usa28msg.h`

- Purpose: protocol definition for USA18/19/28-class devices using the USA28 message layout.
- Important symbols/configuration: `struct keyspan_usa28_portControlMessage`, `struct keyspan_usa28_portStatusMessage`, global control/status/debug structs, and parity-related constants `RX_PARITY_BIT`/`TX_PARITY_BIT`.
- Integration role: `keyspan_usa28_send_setup()` serializes this control struct, while `usa28_instat_callback()` parses modem/status updates from `keyspan_usa28_portStatusMessage`. Comments also define TX/RX packet parity interleaving rules, though the current driver largely avoids parity synthesis.
- Dependencies: consumed by `keyspan.c` and tied to `msg_usa28` in `keyspan_device_details`.
- Risks: parity-capable packet formats are more complex than the current runtime handling suggests; `keyspan_usa28_send_setup()` even leaves `msg.parity = 0` with a comment. That implies incomplete feature coverage against the protocol’s documented capabilities.
- Study notes: compare the protocol comments with the driver’s simplified implementation to see which hardware features are intentionally unsupported.

## `sources/bpf-next/drivers/usb/serial/keyspan_usa49msg.h`

- Purpose: wire-format header for USA49W-family four-port devices, including the shared global-control endpoint model.
- Important symbols/configuration: `struct keyspan_usa49_portControlMessage` adds `portNumber`, `enablePort`, and `disablePort`; `struct keyspan_usa49_globalControlMessage` and `struct keyspan_usa49_portStatusMessage` define shared endpoint traffic. RX error bits and line-control constants mirror other Keyspan families.
- Integration role: `keyspan_usa49_send_setup()` populates `keyspan_usa49_portControlMessage`; `usa49_instat_callback()` parses per-port status; `usa49wg_indat_callback()` depends on the documented multiport framing. For 49WG specifically, `keyspan.c` wraps the control struct in a USB control transfer rather than a bulk/global-control endpoint.
- ABI/tooling relevance: this header defines the device-facing payload for both normal 49W devices and 49WG control packets, so field stability matters.
- Risks: multiple transport modes share the same logical control struct, increasing the chance of transport-specific bugs. Status-suppression behavior is only documented in comments, not clearly surfaced in the driver.
- Study notes: this is the best header to read when studying the driver’s “global shared endpoint” design instead of per-port control endpoints.

## `sources/bpf-next/drivers/usb/serial/keyspan_usa67msg.h`

- Purpose: protocol definition for the USA28XG/USA67-style message format, another variant of the Keyspan control/status ABI.
- Important symbols/configuration: typedef’d structs `keyspan_usa67_portControlMessage`, `keyspan_usa67_portStatusMessage`, and matching global control/status/debug structs. Bit definitions mostly mirror USA26-style semantics.
- Integration role: `keyspan_usa67_send_setup()` fills the control struct, `usa67_instat_callback()` parses the status struct, and `msg_usa67` entries in `keyspan_callbacks[]` reuse USA26-style data callback behavior.
- Dependencies: consumed only through `keyspan.c`; model-specific selection happens via `usa28xg_device_details`.
- Risks: reuse of USA26 data callbacks with USA67 status/control structs suggests the family is partly hybridized in code; any protocol drift between headers and firmware would be easy to miss. Comments remain the main source for packet semantics.
- Study notes: useful for understanding how the driver reuses common data-path code while swapping control/status wire formats.

## `sources/bpf-next/drivers/usb/serial/keyspan_usa90msg.h`

- Purpose: protocol definition for USA19HS/USA90 devices, which add explicit RX/TX mode controls and richer status accounting.
- Important symbols/configuration: `struct keyspan_usa90_portControlMessage` includes `setRxMode`/`rxMode`, `setTxMode`/`txMode`, separate RX/TX flow-control fields, immediate character send fields, and `portEnabled`. Status struct `keyspan_usa90_portStatusMessage` exposes counters and `portState`. Constants define flow-control modes and DMA/by-hand modes.
- Integration role: `keyspan_usa90_send_setup()` uses this layout and toggles DMA-vs-byhand modes based on baud; `usa90_indat_callback()` mirrors that distinction when decoding RX data; `usa90_instat_callback()` consumes the status struct.
- ABI/tooling relevance: the explicit mode fields explain why `keyspan.c` special-cases USA90 in write path sizing and read parsing.
- Risks: runtime behavior depends on a baud threshold (`57600`) rather than a negotiated capability field, so mismatches between host assumptions and firmware mode could corrupt data interpretation. Several status fields are not surfaced to tty users.
- Study notes: this header is the clearest explanation for the USA90-specific branches in `keyspan.c`.

## `sources/bpf-next/drivers/usb/serial/kl5kusb105.c`

- Purpose: usb-serial driver for the KLSI KL5KUSB105/PalmConnect converter, implemented around vendor control requests plus a length-prefixed bulk protocol.
- Important symbols/configuration: `struct klsi_105_port_settings` is the device configuration payload sent with `KL5KUSB105A_SIO_SET_DATA`; `struct klsi_105_private` caches config and modem line state under a spinlock. The driver registers generic throttle/unthrottle but custom open/close/termios/read/write-buffer hooks.
- Data path/integration: `klsi_105_prepare_write_buffer()` prepends a 2-byte little-endian payload length to outgoing bulk data; `klsi_105_process_read_urb()` strips the same header on RX. `klsi_105_open()` programs defaults, enables reading with `KL5KUSB105A_SIO_CONFIGURE_READ_ON`, then hands I/O to the generic usb-serial helpers.
- Dependencies: shared constants come from `kl5kusb105.h`; control transfers use `usb_control_msg_send/recv`; generic bulk transport comes from the usb-serial core. Only a single device ID is matched (`PALMCONNECT_VID/PID`).
- Risks: modem-line interpretation is explicitly incomplete in the header and code. `set_termios()` rejects unsupported data widths by restoring old settings, but parity/stop-bit/flow-control support is mostly disabled rather than emulated. B0 handling is marked FIXME.
- Study notes: this is a cleaner example of a driver that lets the usb-serial core handle most bulk I/O while reserving vendor control messages for configuration and status.

## `sources/bpf-next/drivers/usb/serial/kl5kusb105.h`

- Purpose: constants/header for the KL5KUSB105 driver, defining vendor IDs, baud-rate codes, request IDs, and partial modem-line bit meanings.
- Important symbols/configuration: `kl5kusb105a_sio_b*` baud codes, `kl5kusb105a_dtb_{7,8}`, request IDs `KL5KUSB105A_SIO_SET_DATA`, `..._POLL`, `..._CONFIGURE`, and read on/off values.
- Integration role: all control transfers in `kl5kusb105.c` are parameterized by these constants. The header is effectively the reverse-engineered device command table.
- Risks: `KL5KUSB105A_DSR` and `KL5KUSB105A_CTS` are identical bitmasks, matching the comment that line decoding is unresolved. That uncertainty directly limits `tiocmget()` accuracy.
- Study notes: the header documents the weakest part of the driver: modem-signal semantics were not confidently reverse engineered.

## `sources/bpf-next/drivers/usb/serial/kobil_sct.c`

- Purpose: usb-serial-style driver for KOBIL smart-card terminals, exposing device-specific APDU transport and limited serial control operations over interrupt endpoints and vendor control requests.
- Important symbols/configuration: `struct kobil_private` buffers an outbound APDU until a full protocol block is assembled, tracking `filled`, `cur_pos`, and `device_type`. Product IDs select behavioral differences between Adapter B/K, USBTWIN, and KAAN SIM. Request helpers `kobil_ctrl_send()` and `kobil_ctrl_recv()` wrap vendor control messages defined in `kobil_sct.h`.
- Data path/integration: open path queries hardware/firmware versions, optionally programs baud/parity/stop bits and resets queues, then starts the interrupt-in URB for some device types. `kobil_write()` accumulates bytes until a complete block is present, stops RX for some devices, sends the block in interrupt-out chunks (`port->interrupt_out_size`, typically 8 bytes), and then restarts RX.
- TTY/control behavior: driver provides `ioctl(TCFLSH)`, limited `tiocmget/tiocmset`, termios initialization, and termios updates for supported devices. USBTWIN and KAAN SIM explicitly reject many ioctl/control operations.
- Dependencies: uses usb-serial interrupt URBs rather than bulk endpoints, tty flip helpers, and protocol constants from `kobil_sct.h`. Transport semantics depend on APDU framing inferred from message length bytes inside `priv->buf`.
- Risks: write buffering is protocol-aware but minimally validated; malformed length fields could stall or mis-frame output. `write_room()` is stubbed to `8`. The code uses sleeps between interrupt-out chunks, so throughput and latency are device-tuned rather than robustly flow-controlled.
- Study notes: read `kobil_write()` carefully; it contains most of the device-specific protocol behavior, especially the differing “complete block” checks between Adapter B and the other models.

## `sources/bpf-next/drivers/usb/serial/kobil_sct.h`

- Purpose: request/value constant header for KOBIL smart-card devices.
- Important symbols/configuration: request IDs for baud/parity/stop-bit setup, status-line control, status-line queries, queue purges, and misc version queries. Encoded values like `SUSBCR_SBR_*`, `SUSBCR_SPASB_*`, and `SUSBCR_SSL_*` are combined by `kobil_sct.c`.
- Integration role: `kobil_open()`, `kobil_set_termios()`, `kobil_tiocmset()`, and `kobil_ioctl()` all build their control transfers from this header.
- ABI/tooling relevance: the header effectively describes the device control protocol surface exposed by the driver; it is the reference for interpreting the vendor command/value pairs.
- Risks: line-state flags include both edge and level-style semantics, but the driver only checks a subset. Unsupported commands are filtered in code, not here.
- Study notes: pair this header with `kobil_open()` and `kobil_set_termios()` to see which protocol features are actually exercised.

## `sources/bpf-next/drivers/usb/serial/mct_u232.c`

- Purpose: usb-serial driver for MCT USB-RS232 adapters and compatible rebadges, combining vendor control requests with one bulk/interrupt data path and a second interrupt endpoint for modem/error events.
- Important symbols/configuration: `struct mct_u232_private` caches a redirected `read_urb`, modem/line-control state, last MSR/LSR, and throttle flags. Device table includes MCT, Sitecom, D-Link hub, and Belkin rebadge IDs. `mct_u232_calculate_baud_rate()` has device-specific divisor/code logic depending on product ID.
- Data path/integration: `mct_u232_port_probe()` repurposes `serial->port[1]->interrupt_in_urb` as the actual read URB for port 0, meaning the driver expects a second interrupt-in endpoint. `mct_u232_read_int_callback()` handles both exceptional 2-byte status packets and “usual bulk-in pipe” data delivered through the same callback when `transfer_buffer_length > 2`.
- Control/configuration path: baud is programmed by `mct_u232_set_baud_rate()`, which also sends two undocumented follow-up vendor requests to mimic the Windows driver, including CTS gating. `mct_u232_set_line_ctrl()` sets parity/data bits/stop bits/break. `mct_u232_set_modem_ctrl()` controls DTR/RTS.
- TTY behavior: supports break, DTR/RTS, `tiocmget/set`, `tiocmiwait`, and hardware-flow-control-aware throttle/unthrottle by dropping/restoring RTS. `set_termios()` also handles B0 by dropping DTR/RTS.
- Dependencies: constants and request encodings come from `mct_u232.h`; usb-serial core provides generic icount helpers and wait support. ABI-sensitive behavior depends on exact endpoint topology and vendor request codes.
- Risks: one callback multiplexes both data and status based on URB length, which is brittle. Some vendor requests are explicitly “unknown” and justified only by Windows-driver behavior. Error reporting from LSR is not fully implemented. The port-probe assumption about `serial->port[1]` is non-obvious and device-layout-specific.
- Study notes: this file is a good example of reverse-engineered protocol emulation, especially where undocumented follow-up requests are sent purely for compatibility.

## `sources/bpf-next/drivers/usb/serial/mct_u232.h`

- Purpose: protocol/header file for the MCT driver, defining vendor/product IDs, request numbers, register bit meanings, and extensive reverse-engineering notes.
- Important symbols/configuration: request constants for baud, line control, modem control, and modem status; register bit definitions for LCR/MCR/MSR/LSR; product-specific IDs for Sitecom and Belkin variants. The long comment block documents observed USB protocol behavior and hardware assumptions.
- Integration role: every control/status path in `mct_u232.c` is built from these definitions. The declared `mct_u232_calculate_baud_rate()` prototype matches the `.c` implementation.
- ABI/tooling relevance: the header is effectively both the protocol spec and the reverse-engineering log. It explains why the driver sends “unknown” requests and why one interrupt endpoint carries MSR/LSR events.
- Risks: some definitions are duplicated or imperfect (`MCT_U232_LSR_OE` appears twice), and parts of the protocol remain inferred rather than vendor-documented. The header notes mismatches between observed Windows behavior and current Linux implementation details.
- Study notes: the comment section is high-value context for understanding the seemingly odd control-transfer sequences in the driver.

## `sources/bpf-next/drivers/usb/serial/metro-usb.c`

- Purpose: usb-serial driver for Metrologic USB-POS devices, supporting both bidirectional and unidirectional modes with interrupt-in transport and simple modem-control handling.
- Important symbols/configuration: `struct metrousb_private` stores `throttled` and `control_state` under a spinlock. `metrousb_is_unidirectional_mode()` keys off product ID; `metrousb_calc_num_ports()` enforces that unidirectional devices expose an interrupt-out endpoint. UNI mode uses one-byte commands `UNI_CMD_OPEN`/`UNI_CMD_CLOSE`.
- Data path/integration: open clears halt, refills and submits the interrupt-in URB, then sends `UNI_CMD_OPEN` for unidirectional devices via `usb_interrupt_msg()`. RX callback copies all received bytes into the tty flip buffer and resubmits unless the port is marked throttled. Close kills RX and sends `UNI_CMD_CLOSE`.
- Control path: `metrousb_tiocmset()` updates cached DTR/RTS state and calls `metrousb_set_modem_ctrl()`, which sends a vendor control message. The code derives an `mcr` byte but actually passes `control_state` as `wValue`, so the request semantics are a little opaque from the visible code.
- Dependencies: usb-serial interrupt endpoint support, tty flip helpers, and product/endpoint detection through `calc_num_ports`.
- Risks: throttle only sets a flag; it does not immediately kill the URB, so one more packet may arrive. The callback returns early when throttled and skips resubmission, making unthrottle dependent on explicitly resubmitting the URB. `metrousb_set_modem_ctrl()` computes `mcr` but does not send it as payload, which is worth checking against device expectations.
- Study notes: the main design split is between normal interrupt-in data reception and UNI-mode device activation over interrupt-out commands; this file is short enough to trace completely from open to close.
