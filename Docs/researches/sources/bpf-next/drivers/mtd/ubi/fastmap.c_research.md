# Research: sources/bpf-next/drivers/mtd/ubi/fastmap.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

## `sources/bpf-next/drivers/mtd/ubi/fastmap.c`
Fastmap serialization/deserialization logic. It reconstructs attach information from on-flash fastmap metadata, validates pool/volume/EBA consistency, and writes updated fastmaps after topology or pool changes.

Important symbols/config:
- Sizing/serialization helpers: `ubi_calc_fm_size`, `new_fm_vbuf`, `count_fastmap_pebs`.
- Attach-side builders: `add_aeb`, `add_vol`, `assign_aeb_to_av`, `update_vol`, `process_pool_aeb`, `scan_pool`, `ubi_attach_fastmap`, `find_fm_anchor`, `clone_aeb`, `ubi_scan_fastmap`.
- Runtime helpers: `ubi_fastmap_init_checkmap`, `ubi_fastmap_destroy_checkmap`.
- Write/update path: `ubi_write_fastmap`, `invalidate_fastmap`, `return_fm_pebs`, `ubi_update_fastmap`.
- Debug-only coverage tracking: `init_seen`, `set_seen`, `self_check_seen`.

Dependencies/integration:
- Consumes many on-flash structures from `ubi.h`/media headers (`ubi_fm_sb`, `ubi_fm_hdr`, `ubi_fm_scan_pool`, `ubi_fm_eba`, etc.).
- Uses EBA snapshots, WL tree iteration, protected/used/free/scrub queues, and the fastmap pool machinery from `fastmap-wl.c`.
- `build.c` allocates `ubi->fm_buf` and seeds `fm_disabled`; `eba.c` uses `checkmap` bitmaps created here after fast attach.

Risks:
- The format is self-validating but fragile: wrong magic/version/CRC/pool sizes/image sequence immediately falls back to full scan.
- `scan_pool()` must reconcile post-fastmap mutations, especially free/unmapped PEBs and newer duplicate LEB versions.
- `ubi_update_fastmap()` has a complex recovery path: on write failure it tries to invalidate the current fastmap; if that also fails the device is forced read-only.
- Consistency checks intentionally warn/fail if fastmap “loses” PEBs, because later WL init cannot safely recover.

Study notes:
- Read attach-side and write-side together; the data model is symmetric but not identical because attach also merges pool deltas.
- Fastmap’s purpose is not just speeding boot scans; it also changes runtime invariants, which is why `checkmap` and pool maintenance exist.
