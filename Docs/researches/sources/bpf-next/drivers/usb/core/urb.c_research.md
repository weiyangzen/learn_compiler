# Research: sources/bpf-next/drivers/usb/core/urb.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/urb.c`
- Purpose: core URB object lifecycle, anchoring, validation, submission, and cancellation utilities.
- Important symbols: allocation/refcount APIs `usb_init_urb()`, `usb_alloc_urb()`, `usb_free_urb()`, `usb_get_urb()`; anchor APIs `usb_anchor_urb()`, `usb_unanchor_urb()`, `usb_kill_anchored_urbs()`, `usb_poison_anchored_urbs()`, `usb_wait_anchor_empty_timeout()`, `usb_get_from_anchor()`, `usb_scuttle_anchored_urbs()`; validation/submission `usb_pipe_type_check()`, `usb_submit_urb()`; teardown `usb_unlink_urb()`, `usb_kill_urb()`, `usb_poison_urb()`, `usb_block_urb()`.
- Dependencies: HCD entry points (`usb_hcd_submit_urb`, `usb_hcd_unlink_urb`), KMSAN instrumentation, endpoint descriptor helpers, wait queues, scatterlists, and kref/list primitives.
- Integration role: this is the core contract between USB drivers and host-controller drivers. It normalizes URB shape and semantics before handoff to HCDs and provides standardized shutdown behavior.
- Risks: `usb_submit_urb()` performs extensive sanity checking and silently rewrites some fields like interval and direction flags; periodic scheduling semantics are complex; kill/poison/block rely on `urb->reject` and `use_count` ordering barriers, so misuse around completions can cause subtle bugs.
- Study notes: anchor APIs are not just bookkeeping; they also coordinate wait/wakeup behavior and mass cancellation patterns used heavily during disconnect and PM transitions.
