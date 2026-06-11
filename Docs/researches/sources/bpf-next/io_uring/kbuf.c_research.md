# Research: sources/bpf-next/io_uring/kbuf.c

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/kbuf.c`
Implements provided-buffer management for both legacy buffer lists and mapped buffer rings, including incremental-consumption mode. Important symbols are `io_kbuf_commit`, selection paths (`io_buffer_select`, `io_buffers_select`, `io_buffers_peek`), legacy provide/remove op handlers (`io_provide_buffers_prep`, `io_remove_buffers_prep`, `io_manage_buffers_legacy`), and mapped-ring registration (`io_register_pbuf_ring`, `io_unregister_pbuf_ring`, `io_register_pbuf_status`). It depends on the core request flags/locking helpers from `io_uring.h`, xarray-backed buffer-list lookup, and region allocation via `memmap.h`. Integration role is supplying receive/send paths with user-managed buffer pools while feeding CQE buffer IDs and incremental reuse semantics back into the core. Risks include head/tail synchronization with userspace buffer rings, partial/incremental consumption correctness, upgrade/removal races when requests are in-flight on io-wq, and different recycling rules between locked and unlocked issue contexts. Study notes: compare legacy `io_buffer` list flow versus ring-based `io_uring_buf_ring` flow; many networking multishot paths rely on the latter.
