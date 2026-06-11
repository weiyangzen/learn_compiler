# Research: sources/bpf-next/drivers/usb/chipidea/udc.h

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/chipidea/udc.h`
Purpose: ABI/layout header for ChipIdea gadget transfer structures and request wrappers.

Important symbols/configuration:
- Direction indices: `RX`, `TX`.
- DMA-visible transfer descriptor `struct ci_hw_td` with bitfields like `TD_TERMINATE`, `TD_STATUS_*`, `TD_IOC`, `TD_TOTAL_BYTES`, `TD_MULTO`.
- DMA-visible queue head `struct ci_hw_qh` with `QH_IOS`, `QH_MAX_PKT`, `QH_ZLT`, `QH_MULT`.
- Software tracking nodes: `struct td_node`, `struct ci_hw_req`.
- Public entry points gated by `CONFIG_USB_CHIPIDEA_UDC`: `ci_hdrc_gadget_init`, `ci_hdrc_gadget_destroy`.

Dependencies/integration:
- Consumed by `udc.c`; layout must match controller hardware expectations.
- Uses packed/aligned structures, little-endian fields, Linux `usb_request`, `sg_table`, and list primitives.

Risks:
- Hardware ABI sensitive: any field/layout change breaks DMA descriptor interpretation.
- `TD_ADDR_MASK` and page-array semantics are controller-specific; masking/alignment mistakes would corrupt transfers.

Study notes:
- This file is the descriptor contract between software and the ChipIdea DMA engine.
- `ci_hw_req` embeds `usb_request`, so gadget-layer requests are extended in place rather than wrapped by pointers.
