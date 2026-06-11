# Research: sources/bpf-next/fs/jfs/resize.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/resize.c`
Purpose: online filesystem extension for JFS, including inline log relocation, fsck workspace relocation, block map growth, and inode map adjustment.

Important symbols/configuration: `BLKTODMAPN()` maps block counts to bmap pages. `jfs_extendfs()` computes new log/fsck/fs sizes, may pre-format a moved inline log, quiesces transactions, marks `FM_EXTENDFS` in the superblock, extends the block map via `dbExtendFS()`, grows the bmap file via `xtAppend()`, finalizes the bmap/imap, and updates both primary and secondary superblocks.

Dependencies/integration: uses block-device sizing, JFS log manager (`lmLogFormat/Shutdown/Init`), transaction quiesce/resume, superblock I/O (`readSuper`), bmap/imap helpers (`dbExtendFS`, `dbFinalizeBmap`, `diExtendFS`, `diSync`), and xtree append for the special bmap inode.

Risks: crash recovery depends on the documented sequencing around `FM_EXTENDFS`; this file is effectively part of the recovery protocol. Visible concern: when updating the secondary superblock, it marks `bh` dirty before syncing `bh2`, which looks inconsistent and worth verifying. Another visible quirk: only extension is supported; shrink attempts fail.

Study notes: read it as a staged transaction: validate layout, quiesce, move log if needed, extend allocation metadata, then flip persistent superblock state to finalize.
