# Research: sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_core.h

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_core.h`
- Purpose: Shared API and protocol-neutral declarations for the ETAS ES58X driver family.
- Important symbols/config: global limits (`ES58X_RX_URBS_MAX`, `ES58X_TX_URBS_MAX`), common enums for flags/errors/events/return codes, generic device/channel structs (`es58x_device`, `es58x_priv`, `es58x_parameters`, `es58x_operators`), union `es58x_urb_cmd`, and validation/size macros.
- Dependencies: includes both backend protocol headers (`es581_4.h`, `es58x_fd.h`) and devlink/CAN/USB kernel headers.
- Integration role: establishes the abstraction boundary between the common core and backend-specific encoders/decoders. `es58x_parameters` and `es58x_operators` are effectively the device-family vtable/config object.
- Risks: many helpers are macros relying on array/non-pointer arguments (`es58x_msg_num_element`, `ES58X_SIZEOF_URB_CMD`); misuse would silently break size checks. The flexible-array layout means allocation size must come from `es58x_sizeof_es58x_device()`.
- Study notes: this header is the best place to understand invariants: echo FIFO indexing, channel numbering, URB framing, and supported ctrlmodes are all documented here.
