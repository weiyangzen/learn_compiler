# Research: sources/bpf-next/include/linux/mtd/ubi.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mtd/ubi.h`
- Purpose: internal UBI kernel API for opening volumes, querying device/volume metadata, logical eraseblock I/O, and volume notifications.
- Important symbols: `UBI_ALL`, `UBI_MAX_SG_COUNT`, open modes (`UBI_READONLY`..`UBI_METAONLY`), `struct ubi_volume_info`, `struct ubi_device_info`, `struct ubi_sgl`, notification types, and core ops like `ubi_open_volume*()`, `ubi_leb_read/write/change/erase/map()`, `ubi_sync()`.
- Dependencies/integration: pulls in `linux/scatterlist.h` and `mtd/ubi-user.h`; exposes both metadata (`dev_t`, `struct device *`) and data-path APIs for filesystem/MTD-facing code.
- Risks/study notes: `ubi_sgl_init()` only resets cursors and explicitly does not initialize the underlying scatterlist; `used_bytes/used_ebs` semantics differ for static vs dynamic volumes; `upd_marker` and `corrupted` are mutually exclusive damage signals with different recovery meaning.
