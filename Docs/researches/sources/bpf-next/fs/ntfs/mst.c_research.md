# Research: sources/bpf-next/fs/ntfs/mst.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/mst.c`
Purpose: implements Multi Sector Transfer protection fixup/unfixup for NTFS records.

Important symbols:
- `post_read_mst_fixup()` validates sector trailers against the update-sequence number and restores original trailer words; on mismatch it overwrites in-memory magic with `BAAD`.
- `pre_write_mst_fixup()` increments USN, saves sector trailer words into the USA, and stamps the USN into each sector trailer before writeout.
- `post_write_mst_fixup()` restores original sector trailers after a protected write path.

Dependencies:
- Uses NTFS record layout definitions/macros from `ntfs.h`, including `NTFS_BLOCK_SIZE`, record magic helpers, and MFT structures.

Integration role:
- Mandatory on-disk record integrity layer for MFT and other MST-protected metadata; `mft.c` calls it when reading/writing MFT records.

Risks:
- `post_read_mst_fixup()` treats invalid/missing USA as “not protected” and returns success, which is permissive by design but easy to misread.
- Logging exposes record details on corruption; useful for diagnosis, but it means malformed metadata reaches rate-limited error paths frequently if media is bad.

Study notes:
- Track the sequence `copy from folio -> post_read_mst_fixup()` on read and `memcpy back -> pre_write_mst_fixup()` on write; the in-memory working copy is generally un-fixed-up.
