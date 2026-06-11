# Research: sources/bpf-next/drivers/mtd/ubi/ubi.h

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/ubi.h`
- Purpose: central internal UBI header defining in-memory state, subsystem interfaces, inline helpers, constants, and cross-file contracts.
- Important symbols/configuration: `struct ubi_device`, `ubi_volume`, `ubi_volume_desc`, attach/WL/fastmap helper structs, error enums (`UBI_IO_*`, move results, fastmap results), iteration macros, and inline helpers such as `ubi_alloc_vid_buf()`, `ubi_ro_mode()`, `ubi_io_read_data()`, `ubi_io_write_data()`, `vol_id2idx()`, `idx2vol_id()`.
- Dependencies: pulls in kernel core headers, MTD UBI public headers, and `ubi-media.h`. Declares nearly every internal subsystem entry point used in this file set.
- Integration role: this is the glue contract between attach, I/O, EBA, WL, volume-table, update, block, fastmap, and exported-kernel-API layers. Many invariants in `.c` files assume fields here are updated under the documented locks.
- Risks: the file mixes public-ish inline behavior with internal state layout, so changes ripple widely. Locking comments are critical: `volumes_lock`, `wl_lock`, `ltree_lock`, `device_mutex`, `work_sem`, `fm_*` semaphores all guard overlapping state. Misreading those ownership rules is a likely source of latent bugs.
- Study notes: VID-buffer handling is encoded here, not just in comments in `io.c`. Also note that `ubi_io_write_data()` injects debug power-cut failures before delegating to the generic write path.
