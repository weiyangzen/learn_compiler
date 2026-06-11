# Research: sources/bpf-next/fs/ntfs/dir.h

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/dir.h`
- Purpose: small public interface for NTFS directory support.
- Important symbols: `struct ntfs_name` packages an MFT reference plus filename metadata for lookup callers; `extern __le16 I30[5]` exposes the `$I30` index name; prototypes for `ntfs_lookup_inode_by_name()` and `ntfs_check_empty_dir()`.
- Dependencies: `inode.h` for NTFS inode types and `struct mft_record`.
- Integration role: this header is the contract used by directory lookup code and callers such as higher-level name resolution.
- Risks: `struct ntfs_name` is `__packed` and ends with a flexible array member, so callers must size allocations precisely and avoid assuming normal alignment.
- Study notes: `type/len/name[]` encode the “long name cached vs DOS name only” convention used by `ntfs_lookup_inode_by_name()` to avoid dcache pollution by short names.
