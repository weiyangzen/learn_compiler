# Research: sources/bpf-next/fs/xfs/libxfs/xfs_parent.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_parent.h`
Purpose: public interface for parent-pointer validation, hashing, update context, and repair helpers.

Important symbols/configuration:
- Inline initializers: `xfs_parent_rec_init`, `xfs_inode_to_parent_rec`.
- `struct xfs_parent_args`: reusable context for deferred attr updates (`rec`, `new_rec`, `args`).
- `xfs_parent_start`, `xfs_parent_finish`: allocate/free update context from `xfs_parent_args_cache`.
- Prototypes for add/remove/replace and repair-time lookup/set/unset.

Dependencies:
- Shared by directory, metadir, and repair code.

Integration role:
- Defines the small state object threaded through parent-pointer updates.

Risks:
- `xfs_parent_start` returns `NULL` context when feature disabled; callers must tolerate that path.

Study notes:
- The comments and inline helpers make clear that parent pointers are stored as attr values, not special dir metadata.
