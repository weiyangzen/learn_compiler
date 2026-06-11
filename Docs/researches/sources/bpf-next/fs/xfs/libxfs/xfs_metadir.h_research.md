# Research: sources/bpf-next/fs/xfs/libxfs/xfs_metadir.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_metadir.h`
Purpose: public interface for metadata-directory updates.

Important symbols/configuration:
- `struct xfs_metadir_update`: parent inode, path, parent-pointer args, child inode, transaction, metafile type, lock-state bits.
- Prototypes for load/create/link/commit/cancel/mkdir helpers.

Dependencies:
- Requires metadir feature, transaction, parent-pointer, and inode types.

Integration role:
- Minimal state carrier for multi-step metadir operations.

Risks:
- Lock-state bits imply callers must respect ownership rules; teardown routines depend on them.

Study notes:
- `metafile_type` is part of the update object because inode flagging is done during creation, not after commit.
