# Research: sources/bpf-next/fs/xfs/libxfs/xfs_refcount.h

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount.h`
- Purpose: public interface and invariants for refcount operations and deferred refcount intents.
- Important symbols: `xfs_refcount_encode_startblock`, `enum xfs_refcount_intent_type`, `struct xfs_refcount_intent`, `xfs_refcount_check_domain`, `XFS_REFCOUNT_ITEM_OVERHEAD`, query/update function prototypes, cache lifecycle APIs.
- Key configuration/invariants: domain is encoded into the high bit via `XFS_REFC_COWFLAG`; `xfs_refcount_check_domain` enforces that CoW records must have refcount 1 and shared records must have refcount >= 2.
- Dependencies: shared XFS types (`xfs_btree_cur`, `xfs_trans`, `xfs_rtgroup`, `xfs_perag`) and generic btree range-query helpers.
- Integration role: establishes the contract used by both refcount manipulation code and refcount btree implementation; deferred ops consumers/producers rely on the intent enum and `struct xfs_refcount_intent`.
- Risks: the comment in `xfs_refcount_encode_startblock` shows callers may pass sentinel `rc_domain == -1U` through generic range-query code, so code comparing domains must tolerate non-normal values carefully.
- Study notes: read this header first to understand domain encoding and the split between shared refcounts and CoW staging records.
