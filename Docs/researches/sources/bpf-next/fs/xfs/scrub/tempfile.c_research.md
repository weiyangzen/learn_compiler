# Research: sources/bpf-next/fs/xfs/scrub/tempfile.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/tempfile.c`
- Purpose: lifecycle and locking for hidden repair temp inodes, plus the shared machinery to preallocate, populate, and atomically exchange rebuilt metadata contents.
- Important symbols: `xrep_tempfile_create` builds a root-owned `TMPFILE|UNLINKABLE` inode, marks it private, optionally seeds directories/symlinks, and puts it on the unlinked list; `xrep_tempfile_adjust_directory_tree` / `xrep_tempfile_remove_metadir` retag temp inodes when repairing metadata-tree files; lock helpers manage temp inode `IOLOCK`/`ILOCK`; `xrep_tempfile_prealloc`, `xrep_tempfile_copyin`, `xrep_tempfile_set_isize`, and `xrep_tempfile_roll_trans` manage the rebuilt payload; `xrep_tempexch_*` functions prepare requests, estimate resources, reserve quota, allocate/extend transactions, and perform `xfs_exchange_mappings`; `xrep_tempfile_copyout_local` is the shortform fast path; `xrep_is_tempfile` detects these hidden inodes.
- Dependencies: inode create/quota/bmap/exchange/defer/metadir infrastructure, scrub transaction helpers, tracepoints, xfile-backed buffer staging.
- Integration role: common repair substrate used by file-backed metadata rebuilders such as symlink and realtime summary repair.
- Risks: lock ordering is subtle and explicitly uses trylock/polling to avoid deadlock complaints; tempfiles are unlink-on-drop objects, so callers must complete the exchange atomically before releasing them; quota reservation for exchange is deliberately conservative and easy to regress if exchange accounting changes.
- Study notes: `xrep_tempexch_estimate` handles four local/extents-format combinations because exchmaps itself only works on mapped forks; `xrep_tempfile_copyin` flushes delwri buffers every 512KiB to bound dirty metadata accumulation.
