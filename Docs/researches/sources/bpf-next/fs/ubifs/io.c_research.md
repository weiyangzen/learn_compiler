# Research: sources/bpf-next/fs/ubifs/io.c

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/io.c`
- Purpose: UBIFS low-level I/O and write-buffer subsystem. It wraps UBI operations, validates on-flash nodes, prepares CRC/padding/HMAC state, and implements delayed/aligned writes through `struct ubifs_wbuf`.
- Important symbols/config: `ubifs_ro_mode()` is the central fail-closed path; `ubifs_check_node()` enforces magic/type/length/CRC invariants using `c->ranges[type]`; write-buffer behavior is driven by `c->min_io_size`, `c->max_write_size`, `c->max_write_shift`, and per-head timers.
- Core flow: `ubifs_wbuf_write_nolock()` appends or directly writes nodes, carefully restoring max-write alignment across partial flushes; `ubifs_wbuf_sync_nolock()` flushes only the minimum aligned prefix and recomputes `wbuf->size`; `ubifs_read_node_wbuf()` merges flash and in-RAM buffered bytes so readers can see recently written nodes before flush.
- Dependencies: UBI primitives (`ubi_read`, `ubi_leb_write`, `ubi_leb_change`, `ubi_leb_unmap`, `ubi_leb_map`), crypto/authentication hooks (`ubifs_node_insert_hmac`), CRC32, and background-thread wakeups via the write-buffer timer callback.
- Integration role: every journal/log/GC path writes through this layer. Its alignment and timer semantics are fundamental to UBIFS space efficiency and crash consistency because higher layers assume buffered data is eventually flushed or explicitly synced before destructive operations.
- Risks/study notes: many invariants are alignment-sensitive (`8-byte`, `min_io_size`, `max_write_size`). `ubifs_check_node()` is also a hardening boundary against malformed media images. Read/write paths deliberately special-case `ro_error` and recovery/debug modes; bugs here can corrupt accounting across the entire filesystem.
