# Research: sources/bpf-next/fs/ntfs/bitmap.h

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/bitmap.h`
- Purpose: public API for bitmap operations.
- Important symbols/configuration: exports `ntfs_trim_fs()` and the internal worker `__ntfs_bitmap_set_bits_in_run()`, then wraps it with convenience inlines: `ntfs_bitmap_set_bits_in_run()`, `ntfs_bitmap_set_run()`, `ntfs_bitmap_clear_run()`, `ntfs_bitmap_set_bit()`, and `ntfs_bitmap_clear_bit()`.
- Dependencies: includes `<linux/fs.h>` and `volume.h`.
- Integration role: gives allocation and metadata code compact helpers for manipulating cluster/allocation bitmaps.
- Risks: wrappers hide that the underlying implementation can dirty multiple folios and may perform rollback; callers still need to treat failures as metadata-critical.
- Study notes: the API is intentionally narrow and bit-centric; the complexity lives in `bitmap.c`.
