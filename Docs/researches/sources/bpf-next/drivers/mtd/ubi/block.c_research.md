# Research: sources/bpf-next/drivers/mtd/ubi/block.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/ubi/block.c`
- Purpose: exposes read-only block devices backed 1:1 by UBI volumes, with both boot-time `ubi.block=` parameter support and runtime notifier-driven create/remove/resize.
- Important symbols/configuration: `struct ubiblock` holds the open volume descriptor, blk-mq state, and disk metadata; `ubiblock_set_param()` parses `block=<path|ubi,vol_id|ubi,name>`; `ubiblock_read()` maps sector requests into one or more UBI LEB reads; `ubiblock_create()`, `ubiblock_remove()`, `ubiblock_resize()` manage block devices; `ubiblock_notifier` tracks UBI volume lifecycle events.
- Dependencies: UBI volume APIs (`ubi_open_volume`, `ubi_read_sg`, notifier registration), block layer APIs (`blk_mq`, `gendisk`, `idr`), and kernel parameter parsing.
- Integration role: this is the implementation behind `CONFIG_MTD_UBI_BLOCK`, turning read-only UBI volumes into block devices suitable for filesystems like squashfs/ext4-ro.
- Risks: strictly read-only by design; non-read requests are rejected in `ubiblock_queue_rq()`. Capacity is truncated to 512-byte sectors, with any tail bytes ignored and logged. Device lifetime is concurrency-sensitive, so `devices_mutex` plus per-device `dev_mutex` are critical.
- Study notes: the translation is intentionally simple: block sector -> byte offset -> `(LEB, offset)` inside the volume. The notifier path is how boot-time and runtime volume management stay consistent.
