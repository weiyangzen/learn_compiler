# Research: sources/bpf-next/drivers/usb/usb-skeleton.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usb-skeleton.c`
- Purpose: example USB character driver showing bulk IN/OUT I/O, autosuspend hooks, URB lifetime, disconnect safety, and reset handling.
- Important symbols: `struct usb_skel` caches endpoints, read buffer/URB, inflight write limiting, error state, kref, and disconnect synchronization; `skel_read()` and `skel_write()` are the core file operations; `skel_draw_down()` cancels pending I/O for flush/suspend/reset.
- Dependencies: USB core, character-device style `usb_class_driver`, user copy helpers, semaphores/mutexes/spinlocks, autosuspend helpers.
- Integration role: probe finds one bulk-in and one bulk-out endpoint, allocates persistent read resources, registers a minor node, and file ops expose simple buffered reads and asynchronous writes via anchored URBs.
- Risks: this is intentionally minimal and not protocol-aware; read path shares one persistent URB/buffer and allows only one concurrent reader; write completion records only the last error; disconnect ordering depends on `io_mutex` and URB killing to keep use-after-free away.
- Study notes: `MAX_TRANSFER` stays below `PAGE_SIZE`; `WRITES_IN_FLIGHT` caps memory pressure; reset paths use `pre_reset`/`post_reset` so later opens see `-EPIPE`.
