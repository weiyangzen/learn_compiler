# Research: sources/bpf-next/fs/ntfs/iomap.h

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/iomap.h`
- Purpose: small public header exporting NTFS iomap operation tables and the direct-I/O zeroing helper.
- Important symbols: externs for `ntfs_*_iomap_ops`, `ntfs_writeback_ops`, `ntfs_iomap_folio_ops`, and `ntfs_dio_zero_range()`.
- Dependencies: includes kernel `pagemap.h`/`iomap.h` and NTFS `volume.h`/`inode.h`.
- Integration role: shared declaration point for code that binds NTFS inode/address-space operations to iomap helpers.
- Risks: thin header, but any op-table mismatch here becomes link-time or runtime dispatch breakage.
- Study notes: read together with `iomap.c`; there is no extra policy here.
