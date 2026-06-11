# Research: sources/bpf-next/include/xen/interface/io/kbdif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/kbdif.h`
Purpose: virtual keyboard/pointer/multitouch ABI plus XenStore feature negotiation keys. Important symbols are `XENKBD_TYPE_*`, `XENKBD_MT_EV_*`, XenStore field-name macros, event structs `xenkbd_motion`, `xenkbd_key`, `xenkbd_position`, `xenkbd_mtouch`, and shared-page/ring macros around `struct xenkbd_page`; integration role is backend-to-frontend input delivery paired with optional frontend feature requests. Risks/study notes: fixed `40`-byte packet ABI, unknown-event handling is asymmetric (frontend ignores unknown in-events, out-events are errors), `page-ref` is obsolete, and multitouch contact IDs are reusable only after `XENKBD_MT_EV_UP`.
