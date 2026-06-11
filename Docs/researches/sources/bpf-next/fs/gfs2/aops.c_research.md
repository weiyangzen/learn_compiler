# Research: sources/bpf-next/fs/gfs2/aops.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/aops.c`
- Purpose: provides GFS2 address-space operations for normal and journaled-data files, including read, writeback, truncate/invalidate, block mapping, and internal-file reads.
- Important symbols/config: `gfs2_aops`, `gfs2_jdata_aops`, `gfs2_set_aops`, `gfs2_writepages`, `gfs2_jdata_writepages`, `gfs2_readahead`, `gfs2_read_folio`, `gfs2_release_folio`, `gfs2_invalidate_folio`, `adjust_fs_space`.
- Dependencies/integration: mixes iomap paths for ordinary files with buffer-head paths for jdata/stuffed cases; interacts with transactions/logging (`gfs2_trans_*`, `gfs2_log_flush`), block mapping (`gfs2_block_map`), and statfs updates.
- Risks: jdata mode is much more stateful: `folio_test_checked`, revoke/journal interactions, and transaction ordering matter. `adjust_fs_space` mutates statfs after rindex growth and depends on journaled metadata updates.
- Study notes: the file cleanly splits “plain iomap-backed” vs “journaled data via buffer heads”; `gfs2_read_folio` selects among iomap, stuffed-file copyout, and `mpage_read_folio`.
