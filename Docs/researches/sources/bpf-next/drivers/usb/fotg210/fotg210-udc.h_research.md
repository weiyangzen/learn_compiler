# Research: sources/bpf-next/drivers/usb/fotg210/fotg210-udc.h

Source group: `group-003413-625e614ba5b2`
Grouped report: `Docs/researches/groups/group-003413-625e614ba5b2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/fotg210-udc.h`

- Purpose: device-controller private header. It defines register offsets/bitfields, endpoint/request/controller structs, and gadget-side helper macros for the FOTG210 UDC.
- Important symbols/configuration:
  - Core state structs: `fotg210_request`, `fotg210_ep`, `fotg210_udc`.
  - Register maps cover interrupt groups, endpoint max-packet registers, FIFO mapping/configuration, DMA control, and control endpoint status.
  - Limits `FOTG210_MAX_NUM_EP` = 5 and `FOTG210_MAX_FIFO_NUM` = 4 shape the driver’s static endpoint/fifo arrays.
- Dependencies/integration:
  - Consumed directly by [`fotg210-udc.c`](sources/bpf-next/drivers/usb/fotg210/fotg210-udc.c).
  - `struct fotg210_udc` embeds Linux gadget objects and keeps a backpointer to shared `struct fotg210`.
- Risks:
  - Many macros rely on endpoint/fifo numbers being 1-based in hardware programming but 0-based in arrays; off-by-one mistakes are easy.
  - Several field encodings are composed with shifts in macros such as `EPMAP_*`, `FIFOMAP_*`, `FIFOCF_*`; they deserve scrutiny if endpoint routing misbehaves.
  - The struct advertises general endpoint capabilities, but the implementation comments imply only partial transfer-type support.
- Study notes:
  - This header is the map for understanding UDC register writes; pairing each helper in the C file with its macro here makes the control flow much easier to follow.
