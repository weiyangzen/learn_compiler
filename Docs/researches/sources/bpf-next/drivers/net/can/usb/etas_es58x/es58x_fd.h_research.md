# Research: sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_fd.h

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_fd.h`
- Purpose: Wire-format definitions for ETAS ES58X FD-family devices.
- Important symbols/config: command type/ID enums, FD ctrlmode bits, tx/rx config and frame structs, fixed-size maxima for bulk transfer, and packed `struct es58x_fd_urb_cmd`.
- Dependencies: consumed by `es58x_fd.c` and shared through `union es58x_urb_cmd` in the core header.
- Integration role: defines the backend ABI for CAN vs CAN FD command types, variable-length TX/RX frame encoding, echo message format, and enable-channel configuration including TDC.
- Risks: the union inside TX/RX frame structs uses `dlc` for classical CAN and `len` for CAN FD, so callers must branch on command type/flags rather than treating fields generically; FD-family channel numbering starts at 0, unlike ES581.4.
- Study notes: `ES58X_FD_CAN_CONF_LEN` vs `ES58X_FD_CANFD_CONF_LEN` is important: the config payload is truncated for classical CAN mode.
