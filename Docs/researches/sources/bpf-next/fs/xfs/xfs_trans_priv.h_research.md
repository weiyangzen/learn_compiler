# Research: sources/bpf-next/fs/xfs/xfs_trans_priv.h

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_trans_priv.h`
- Purpose: private transaction/AIL declarations shared within XFS transaction internals.
- Important symbols: `struct xfs_ail_cursor`, `struct xfs_ail`, inline helpers `xfs_ail_min`, `xfs_trans_ail_update`, `xfs_ail_push`, `xfs_ail_push_all`, `xfs_ail_get_push_target`, `xfs_ail_assign_tail_lsn`, `xfs_trans_ail_copy_lsn`.
- Dependencies/config: relies on list heads, spinlocks, waitqueues, kthread state, and `xfs_lsn_t`; `BITS_PER_LONG` gates whether LSN copying needs locking on 32-bit.
- Integration role: defines the shared AIL state layout and exposes the core insertion/deletion/traversal hooks used by transaction commit, shutdown, and push-daemon code.
- Risks: the cursor comment documents the tagged-pointer invalidation scheme; anyone touching cursor semantics must preserve lock-held traversal guarantees. `__releases(ailp->ail_lock)` annotations are important for call-chain reasoning.
- Study notes: this header is the map for understanding `xfs_trans_ail.c`; most interesting behavior is implemented there.
