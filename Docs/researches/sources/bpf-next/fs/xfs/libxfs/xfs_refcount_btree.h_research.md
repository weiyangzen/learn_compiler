# Research: sources/bpf-next/fs/xfs/libxfs/xfs_refcount_btree.h

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount_btree.h`
- Purpose: exposes refcount btree layout macros, cursor init, sizing, reserve, staging, and cache APIs.
- Important symbols: `XFS_REFCOUNT_BLOCK_LEN`, `XFS_REFCOUNT_{REC,KEY,PTR}_ADDR`, `xfs_refcountbt_init_cursor`, `xfs_refcountbt_maxrecs`, `xfs_refcountbt_calc_reserves`, `xfs_refcountbt_commit_staged_btree`.
- Dependencies: generic btree/block types plus mount/perag/transaction types.
- Integration role: shared by kernel code and userspace tooling; the address macros are explicitly noted as used from userspace even if not referenced locally.
- Risks: layout macros encode raw on-disk packing assumptions, so any structure-size change is ABI-sensitive.
- Study notes: useful as the quick map of refcountbt block layout before reading the `.c` verifier and comparator code.
