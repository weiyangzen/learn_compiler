# Research: sources/bpf-next/fs/ntfs/inode.h

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/inode.h`
- Purpose: defines the NTFS in-memory inode extension layered on top of VFS `struct inode`, plus inode-state bit helpers and inode lifecycle/API declarations.
- Important symbols: `struct ntfs_inode` is the central state carrier: size/runlist/MFT locks, cached sizes (`data_size`, `initialized_size`, `allocated_size`), attribute identity (`type`, `name`, `name_len`), extent linkage (`nr_extents`, `ext`), and special per-kind state in `itype.index` / `itype.compressed`. `enum { NI_* }` defines the inode state machine. `NINO_FNS` / `TAS_NINO_FNS` generate the bitops API such as `NInoNonResident()`, `NInoSetDirty()`, `NInoTestSetFileNameDirty()`.
- Dependencies: relies on kernel inode/folio/locking primitives and NTFS types like `struct ntfs_volume`, `struct runlist`; includes `debug.h`.
- Integration role: this header is the contract used by inode lookup, attribute I/O, truncation, extent attachment, stat/setattr, MFT writeback, and iomap-facing code. `NTFS_I()` / `VFS_I()` bridge VFS and NTFS layers.
- Risks: many fields are protected by different locks (`size_lock`, `mrec_lock`, `runlist.lock`, `extent_lock` elsewhere), so correctness depends on strict lock discipline. The `nr_extents`/`ext` union and fake-inode semantics (`NI_Attr`) are easy misuse points. `ntfs_commit_inode()` ignores `__ntfs_write_inode()` return value.
- Study notes: track how `initialized_size` vs `data_size` vs `allocated_size` are updated, and where `NI_RunlistDirty`, `NI_FileNameDirty`, and `NI_AttrList*` transition.
