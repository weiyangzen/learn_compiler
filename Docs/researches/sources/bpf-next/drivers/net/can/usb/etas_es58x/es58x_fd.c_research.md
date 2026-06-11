# Research: sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_fd.c

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_fd.c`
- Purpose: Protocol backend for ETAS ES582.1 and ES584.1 CAN FD devices.
- Important symbols/config: dynamic message-size macro `es58x_fd_sizeof_rx_tx_msg`, command-type selection via `es58x_fd_cmd_type()`, command dispatch in `es58x_fd_handle_urb_cmd()`, bit-timing conversion helper, and exported `es58x_fd_param` / `es58x_fd_ops`.
- Dependencies: shared core helpers for validation, RX/error delivery, echo handling, timestamp sync, and generic command return processing; protocol constants/structs from `es58x_fd.h`.
- Integration role: encodes CAN/CAN FD TX batches, decodes variable-length RX batches, handles compact echo packets, and builds enable-channel configuration messages including FD data timing and optional TDC settings.
- Risks: FD/classical frames cannot be mixed inside one bulk URB, so batching logic in the core relies on this backend’s restrictions; echo packets only carry 8-bit packet indices, so reconstruction depends on the local `tx_tail` high bits; `RX_MSG` parsing walks a raw byte buffer and is sensitive to corrupted `len`/`flags`.
- Study notes: compare with `es581_4.c` to see how the shared core abstracts two very different wire protocols. The comments explain hardware-register-to-functional-value conversions for bit timing.
