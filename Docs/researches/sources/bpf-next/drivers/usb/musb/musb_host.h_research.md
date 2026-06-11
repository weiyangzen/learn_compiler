# Research: sources/bpf-next/drivers/usb/musb/musb_host.h

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_host.h`
- Purpose: host-side public header defining the queue-head structure and exported host helpers/stubs.
- Important symbols: `struct musb_qh` stores endpoint binding, register precomputations, offsets, interval, hub addressing, SG iterator state, and periodic-transfer bookkeeping; `first_qh()` and `next_urb()` expose queue head access patterns.
- Dependencies: scatterlist API, usbcore endpoint/URB structures, core `struct musb`.
- Integration role: shared state definition for `musb_host.c`, root-hub code, and core code invoking host-mode entry points.
- Risks: `musb_qh` mixes long-lived scheduling metadata with per-transfer mutable fields like `offset`, `segsize`, and `iso_idx`; stale `hep->hcpriv` or `hw_ep` pointers would be dangerous after giveback/deschedule.
- Study notes: use this file to decode the queueing and muxing logic in `musb_host.c`; especially `mux`, `is_ready`, `hb_mult`, and SG-related fields.
