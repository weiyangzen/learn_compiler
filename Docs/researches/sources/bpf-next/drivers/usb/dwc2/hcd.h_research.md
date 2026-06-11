# Research: sources/bpf-next/drivers/usb/dwc2/hcd.h

Source group: `group-003408-7dc21814afa3`
Grouped report: `Docs/researches/groups/group-003408-7dc21814afa3_research.md`

## `sources/bpf-next/drivers/usb/dwc2/hcd.h`

Purpose: host-mode public/private header defining the core software objects (`dwc2_host_chan`, `dwc2_qh`, `dwc2_qtd`, `dwc2_hcd_urb`, `dwc2_tt`), scheduling enums/helpers, and HCD/DDMA function prototypes.

Important symbols/configuration:
- Transfer/state objects:
  - `struct dwc2_host_chan`: per-hardware-channel execution state, including DMA addresses, split fields, PID, halt flags, descriptor-DMA metadata.
  - `struct dwc2_qh`: per-endpoint scheduling state, including bandwidth/schedule info, TT state, descriptor list pointers, timers.
  - `struct dwc2_qtd`: per-URB execution state, including control phase, split/isoc progress, error counters.
  - `struct dwc2_hcd_urb`: internal URB wrapper used instead of Linux `struct urb` in lower layers.
  - `struct dwc2_tt`: DWC2-owned data hung from `usb_tt->hcpriv`, mainly low-speed periodic bitmaps and refcounting.
- Enums/macros:
  - `enum dwc2_control_phase`, `enum dwc2_transaction_type`.
  - PID aliases `DWC2_HC_PID_*`.
  - Split position aliases `DWC2_HCSPLT_XACTPOS_*`.
  - `dwc2_qh_is_non_per()`, `URB_GIVEBACK_ASAP`, `URB_SEND_ZERO_PACKET`.
- Inline helpers:
  - Pipe inspection (`dwc2_hcd_get_ep_num`, `_is_pipe_*`, `_get_maxp*`, `_get_dev_addr`).
  - Frame arithmetic (`dwc2_frame_num_gt/le/inc/dec`, `dwc2_full_frame_num`, `dwc2_micro_frame_num`).
  - Register helpers (`dwc2_hsotg_to_hcd()`, `disable_hc_int()`, `dwc2_read_hprt0()`, `dwc2_read_core_intr()`).
  - URB wrapper accessors for status, length, isoc descs, bandwidth allocation checks.

Dependencies:
- Relies on USB core types/macros (`USB_ENDPOINT_XFER_*`, `USB_DIR_IN`, `usb_tt`, `usb_host_endpoint`, `urb`).
- Assumes register and bitfield definitions from `core.h`/other DWC2 headers (`TSIZ_*`, `HCSPLT_*`, `HFNUM_MAX_FRNUM`, `FRLISTEN_64_SIZE`).
- Declares interfaces implemented across `hcd.c`, `hcd_ddma.c`, and `hcd_queue.c`.

Integration role:
- Shared contract across all host-side DWC2 implementation files.
- Encodes how scheduler state, DMA descriptors, split transactions, and bandwidth metadata are carried between enqueue, execution, and completion paths.

Risks:
- Many bitfields are tightly packed and hardware-shaped; changing sizes/order would be ABI-like breakage inside the driver.
- `dwc2_hcd_qtd_unlink_and_free()` only deletes list linkage and frees memory; callers must ensure completion/cleanup already happened.
- `dwc2_read_hprt0()` intentionally masks write-clear bits; bypassing it when modifying `HPRT0` can cause accidental status clears.
- Frame comparison helpers depend on modulo arithmetic assumptions; misuse can create subtle schedule rollover bugs.

Study notes:
- This header is the quickest way to understand the driver’s state model.
- `dwc2_qh` contains both USB scheduling semantics and DDMA-only fields; not every field is active in every mode.
- The comments are unusually detailed and are worth treating as the primary design notes for host scheduling behavior.
