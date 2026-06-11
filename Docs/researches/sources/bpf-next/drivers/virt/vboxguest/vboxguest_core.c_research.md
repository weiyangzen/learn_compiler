# Research: sources/bpf-next/drivers/virt/vboxguest/vboxguest_core.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_core.c`
- Purpose: main VirtualBox guest core runtime for host communication, session lifecycle, ioctl dispatch, event/capability tracking, heartbeat, balloon handling, and IRQ-side event demux.
- Important symbols: `vbg_core_init/exit`, `vbg_core_ioctl`, `vbg_core_isr`, `vbg_core_open_session/close_session`; helper state machines around `event_filter_tracker`, `set_guest_caps_tracker`, `pending_events`, `mem_balloon`, and heartbeat timer.
- Dependencies: relies heavily on `vbg_req_alloc/free/perform`, HGCM helpers from `vboxguest_utils.c`, protocol structs/constants from `vmmdev.h`, and device/session types from `vboxguest_core.h`.
- Integration role: sits between Linux-facing frontends (`vboxguest_linux.c`) and the VirtualBox VMMDev ABI; preallocates request buffers used in hot paths/IRQ/workqueue paths and translates VBox status codes into Linux errno for ioctl consumers.
- Risks: teardown does not visibly cancel `mem_balloon.work` in `vbg_core_exit`, so balloon work could race device removal/freeing of preallocated requests; many host interactions intentionally tolerate partial failure, which preserves bootability but can leave degraded state; capability/event updates rely on mixed mutex/spinlock discipline that is correct only if callers respect comments.
- Study notes: ioctl handling is split into fixed-size and variable-size requests, with explicit validation of sizes, client IDs, and HGCM parameter types; session-scoped filters/capabilities are reference-counted per bit via `vbg_track_bit_usage`; IRQ path consumes `ACKNOWLEDGE_EVENTS`, handles HGCM and balloon internally, and pushes remaining events into `pending_events` for waiters.
