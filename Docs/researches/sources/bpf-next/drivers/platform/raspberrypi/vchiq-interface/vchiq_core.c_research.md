# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_core.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_core.c`
- Purpose: Core VCHIQ protocol engine: slot/shared-memory transport, connection handshake, service lifecycle, control/data message queues, bulk DMA/pagelist handling, remote-event signaling, pause/resume, and state/debug dumping.
- Key symbols: protocol message IDs/macros (`VCHIQ_MSG_*`, `MAKE_*`), service lookup/refcount helpers, `queue_message()/queue_message_sync()`, `parse_message()/parse_rx_slots()`, thread funcs `slot_handler_func`, `recycle_func`, `sync_func`, service lifecycle functions `vchiq_add_service_internal`, `vchiq_open_service_internal`, `vchiq_close_service_internal`, bulk paths `vchiq_bulk_xfer_*`.
- Dependencies: `struct vchiq_state` shared-memory layout from public headers, DMA APIs, pinned user pages, kernel threads/completions/RCU, platform callbacks from `vchiq_arm.c`.
- Integration role: this is the protocol/transport heart used by both kernel clients and the optional userspace cdev; everything else layers on top of its state machine and exported functions.
- Risks: concurrency is intricate across mutexes, spinlocks, completions, RCU, and shared-memory barriers; many paths translate interrupted waits into retryable `-EAGAIN`; pagelist/fragment handling is ABI-sensitive and cache-line dependent; malformed slot contents trigger warnings but parsing continues in places.
- Study notes: important invariants are slot size/power-of-two static assertions, service handle composition with `handle_seq`, and the claimed-message mechanism (`VCHIQ_MSGID_CLAIMED`) that couples message lifetime to slot recycling.
