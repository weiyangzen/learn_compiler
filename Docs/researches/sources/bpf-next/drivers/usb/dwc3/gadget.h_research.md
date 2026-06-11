# Research: sources/bpf-next/drivers/usb/dwc3/gadget.h

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/gadget.h`
- Purpose: gadget-mode local header for DWC3 endpoint/request helpers and DEPCFG/DEPXFERCFG bitfield macros.
- Important symbols/configuration: `to_dwc3_ep()`, `gadget_to_dwc()`, `to_dwc3_request()`, `next_request()`, `dwc3_gadget_move_started_request()`, `dwc3_gadget_move_cancelled_request()`, `dwc3_gadget_ep_get_transfer_index()`, `dwc3_gadget_dctl_write_safe()`.
- Dependencies: `linux/usb/gadget.h`, list helpers, and `io.h` for safe DCTL writes / register reads.
- Integration role: small but central glue used throughout `gadget.c` and EP0 code; it codifies request-list state transitions and exposes gadget-side entry points.
- Risks: the inline list movers assume caller-held locking and correct request ownership; misuse would corrupt queue state. The “safe” DCTL writer intentionally strips link-state request bits, so callers must not expect it to preserve pending ULSTCHNGREQ.
- Study notes: the macros here explain a large part of `gadget.c` register programming; keep them nearby when reading DEPCFG/DEPCMD call sites.
