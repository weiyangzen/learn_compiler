# Research: sources/bpf-next/drivers/mtd/ubi/vtbl.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/vtbl.c`
- Purpose: on-flash volume table management: validation, creation of an empty layout volume, repair of duplicated layout-volume copies, in-RAM table updates, and initialization of in-memory `ubi_volume` objects from the table plus attach info.
- Important symbols/configuration: `ubi_change_vtbl_record()`, `ubi_vtbl_rename_volumes()`, `ubi_read_volume_table()`, helpers `ubi_update_layout_vol()`, `vtbl_check()`, `process_lvol()`, `create_vtbl()`, `create_empty_lvol()`, `init_volumes()`, `check_attaching_info()`. The static `empty_vtbl_record` gets its canonical CRC initialized in `ubi_read_volume_table()`.
- Dependencies: depends on attach-layer types (`ubi_attach_info`, `ubi_ainf_volume`, `ubi_ainf_peb`), EBA atomic LEB change, low-level metadata I/O, fastmap checkmap initialization, and volume-debug dump helpers.
- Integration role: this file bridges raw attached-media discovery and final runtime volume objects. It is the authority for deciding whether the layout volume is valid, recoverable from one surviving copy, or must be freshly created.
- Risks: repair logic assumes LEB0 is newer if both copies are valid but different, matching the documented update order. `init_volumes()` allocates `ubi_volume` objects directly from the table and only later cross-checks attach info; any mismatch becomes a hard attach failure. Static-volume emptiness vs total corruption is explicitly unresolved when no LEBs are found.
- Study notes: this file encodes the backward-compatibility choice to keep two volume-table copies even though atomic LEB change would make one enough. It also reserves space/alignment for the in-RAM table using `ALIGN(..., ubi->min_io_size)`.
