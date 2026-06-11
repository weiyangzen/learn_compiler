# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-debug.h

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-debug.h`
- Purpose: inline debug-format helpers for decoding controller/device interrupts and dumping endpoint TRB rings.
- Important symbols:
  - `cdns3_decode_usb_irq()`: formats `usb_ists` bits into human-readable events.
  - `cdns3_decode_ep_irq()`, `cdns3_decode_epx_irq()`, `cdns3_decode_ep0_irq()`: format endpoint interrupt status.
  - `cdns3_dbg_ring()`: dumps TRB ring contents, dequeue/enqueue indices, free TRBs, and DMA addresses.
- Dependencies:
  - Requires `core.h` for register bit definitions and endpoint/TRB types.
  - Uses `usb_speed_string()`, `le32_to_cpu()`, and `cdns3_trb_virt_to_dma()`.
- Integration role:
  - Pure diagnostics; no control flow. Intended for trace/dev_dbg paths elsewhere.
- Risks:
  - Uses repeated `sprintf` into caller-provided buffers with no visible length parameter; caller must size the buffer safely.
  - `cdns3_dbg_ring()` assumes ring size from `GET_TRBS_PER_SEGMENT(priv_ep->type)` and prints all entries, which can be large.
- Study notes:
  - Good quick reference for which `USB_ISTS_*` / `EP_STS_*` bits the driver considers meaningful.
  - The ring dump exposes the controller’s producer/consumer model used heavily in `cdns3-gadget.c`.
