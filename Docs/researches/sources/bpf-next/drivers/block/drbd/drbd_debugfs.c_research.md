# Research: sources/bpf-next/drivers/block/drbd/drbd_debugfs.c

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_debugfs.c`
- Purpose: Exposes DRBD runtime diagnostics through debugfs for resources, connections, devices, and peer devices.
- Important symbols/config: root directories `drbd`, `resources`, `minors`; `in_flight_summary`, `callback_history`, `oldest_requests`, `act_log_extents`, `resync_extents`, `data_gen_id`, and `ed_gen_id` files; `drbd_single_open()` safely pins objects with `kref_get_unless_zero()` before opening seq files.
- Dependencies: debugfs, seq_file, DRBD internal structures (`drbd_request`, timing details, resource/device/connection lists), socket internals (`tcp_sock`) for buffer stats, and LRU-cache dump helpers.
- Integration role: strictly observability. It turns internal request state, metadata I/O activity, bitmap I/O, AL/resync cache state, callback history, and generation IDs into operator-readable debugfs views.
- Risks: many snapshots are intentionally racy and approximate; outputs depend on internal structure stability; direct inspection of socket queue counters and unlocked copied structs (`md_io`, timing details) can show transient inconsistencies, though code documents this.
- Study notes: `in_flight_summary_show()` is the highest-value overview because it aggregates pending bitmap I/O, metadata I/O, peer requests, AL waiters, and transfer-log summaries. The file also demonstrates DRBD’s kref/debugfs lifetime discipline.
