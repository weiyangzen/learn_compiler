# Research: sources/bpf-next/drivers/usb/early/xhci-dbc.h

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/early/xhci-dbc.h`
- Purpose: register, TRB, ring, context, descriptor-string, and state definitions for the early xHCI DbC implementation.
- Important symbols/configuration: `struct xdbc_regs`, `struct xdbc_trb`, `struct xdbc_context`, `struct xdbc_state`, `XDBC_FLAGS_*`, endpoint-ID compatibility defines for AMD vs Intel (`XDBC_EPID_*`), packet/ring sizing, and doorbell helpers.
- Dependencies: xHCI 64-bit register helpers and USB descriptor types.
- Integration role: shared ABI/structure contract for `xhci-dbc.c`; it encodes both hardware layout and the driver’s in-memory model.
- Risks: endpoint-ID dual definitions document a hardware interpretation mismatch; code must accept both. Fixed sizes like `XDBC_MAX_PACKET`, `XDBC_TRBS_PER_SEGMENT`, and single-page allocations are part of the design contract.
- Study notes: this header is the fastest way to map the `xhci-dbc.c` control/data structures onto the underlying xHCI debug capability specification.
