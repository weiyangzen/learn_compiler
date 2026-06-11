# Research: sources/bpf-next/fs/ntfs/time.h

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs/time.h`
- Purpose: inline conversion between Linux `timespec64` and NTFS 100 ns timestamps.
- Important symbols/config:
  - `NTFS_TIME_OFFSET` encodes the 1601-to-1970 epoch delta.
  - `utc2ntfs()`, `get_current_ntfs_time()`, `ntfs2utc()`.
- Dependencies/integration:
  - Uses `ktime_get_coarse_real_ts64()` and `div_s64_rem()`.
  - Intended for on-disk timestamp fields elsewhere in the NTFS driver.
- Risks:
  - Uses coarse real time for “current time”, so precision is intentionally limited.
  - Conversion assumes NTFS timestamp semantics without extra timezone handling.
- Study notes:
  - Straightforward arithmetic; useful as a reference when reading inode timestamp serialization.
