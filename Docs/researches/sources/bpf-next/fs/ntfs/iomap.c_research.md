# Research: sources/bpf-next/fs/ntfs/iomap.c

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/iomap.c`
- Purpose: implements NTFS `iomap` read/write/seek/writeback hooks for resident and non-resident attributes, including delayed allocation, direct I/O zeroing, and writeback remapping.
- Important symbols: `ntfs_read_iomap_begin_resident()` returns `IOMAP_INLINE` using a temporary page copy of resident attribute data. `ntfs_read_iomap_begin_non_resident()` maps runlist extents to `IOMAP_MAPPED`, `IOMAP_HOLE`, `IOMAP_DELALLOC`, or `IOMAP_UNWRITTEN` based on LCN state and `initialized_size`. `ntfs_write_simple_iomap_begin_non_resident()` marks holes as `LCN_DELALLOC` in the runlist and may zero boundary clusters. `ntfs_write_da_iomap_begin_non_resident()` calls `ntfs_attr_map_cluster()` for allocation/writeback paths. Exported ops: `ntfs_read_iomap_ops`, `ntfs_write_iomap_ops`, `ntfs_seek_iomap_ops`, `ntfs_page_mkwrite_iomap_ops`, `ntfs_dio_iomap_ops`, `ntfs_writeback_ops`.
- Dependencies: uses iomap core, folio/page APIs, block-device zeroout, and many NTFS helpers from `attrib.h`, `mft.h`, `ntfs.h`, `iomap.h`.
- Integration role: this is the filesystem/data-path bridge between NTFS runlists/MFT attributes and generic buffered I/O, DIO, page faults (`mkwrite`), zero-range, and writeback.
- Risks: heavy lock interplay around `runlist.lock` and `mrec_lock`; several error exits manually unlock both, so maintenance risk is high. Correct handling of `initialized_size` is security-sensitive because stale disk contents must not leak. Resident-attribute paths allocate temporary pages and depend on `iomap_end` cleanup. `ntfs_iomap_valid()` only treats `LCN_DELALLOC` as valid for stale-cache detection.
- Study notes: pay attention to the NTFS-specific “single continuous unwritten region” model described in comments; it drives why seek and zero-range use different `need_unwritten` behavior.
