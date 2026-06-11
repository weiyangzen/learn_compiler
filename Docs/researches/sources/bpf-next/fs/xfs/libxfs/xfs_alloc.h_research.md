# Research: sources/bpf-next/fs/xfs/libxfs/xfs_alloc.h

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_alloc.h`
- Purpose: public interface and shared types for free-space allocation/freeing.
- Important symbols: `struct xfs_alloc_arg` is the central call contract, carrying transaction, mount, AG, size/alignment constraints, locality range, datatype flags, owner info, and reservation type. Allocation mode flags (`XFS_ALLOC_FLAG_*`) and free flags (`XFS_FREE_EXTENT_*`) encode behavior knobs. The header also declares deferred free item structures and autoreap helpers.
- Dependencies: ties together transactions, per-AG state, btree cursors, owner/rmap semantics, and deferred-work infrastructure.
- Integration role: all higher-level XFS code allocates or frees blocks through these APIs and fills `xfs_alloc_arg` to describe constraints.
- Risks: many fields in `xfs_alloc_arg` are interdependent (`minlen/maxlen`, `alignment`, `mod/prod`, `minleft`, locality range, `resv`); callers that violate invariants rely on defensive checks in the implementation.
- Study notes: learn `xfs_alloc_arg` thoroughly before reading allocator code; most control flow in `xfs_alloc.c` is just interpreting this struct.
