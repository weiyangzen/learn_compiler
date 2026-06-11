# Research: sources/bpf-next/fs/btrfs/block-rsv.c

Source group: `group-003530-9531e93efc50`
Grouped report: `Docs/researches/groups/group-003530-9531e93efc50_research.md`

## `sources/bpf-next/fs/btrfs/block-rsv.c`
- Purpose: metadata reservation engine. It manages “block reserves” as per-purpose buckets of metadata budget (`size` wanted vs `reserved` currently held), backed by `space_info->bytes_may_use`.
- Important symbols: `btrfs_block_rsv_add()`, `btrfs_block_rsv_refill()`, `btrfs_block_rsv_use_bytes()`, and `btrfs_block_rsv_release()` are the core reserve/use/release operations; `block_rsv_release_bytes()` optionally spills excess into delayed-refs or global reserves; `btrfs_update_global_block_rsv()` sizes the global reserve from important tree roots; `btrfs_use_block_rsv()` picks a reserve for a tree operation and contains the fallback path to global reserve or emergency flushing.
- Configuration/behavior notes: the large opening comment is the real design spec. It distinguishes reserve types like global, delayed refs, chunk, tree-log, temp, and delalloc. `btrfs_use_block_rsv()` intentionally refuses to burn global reserve for log-tree work, pushing fsync toward transaction commit instead.
- Dependencies: `space-info` for bytes accounting and ticket granting, transaction/root state for picking the right reserve, and block-group policy indirectly through `CHUNK_ALLOC_FORCE` on space exhaustion.
- Integration role: this file is the allocator-side metadata budget layer that keeps tree operations from directly fighting over raw free space. Block-group code consumes it for system-chunk reservations and for global reserve initialization/release.
- Main risks: accounting spans two resources at once (`reserved/size` and qgroup reserve fields); reserve release may redirect bytes to a different reserve; global-reserve sizing depends on tree-root usage snapshots; emergency flush fallback can mask under-reservation bugs until late.
- Study notes: read top-down: the opening comment, then the basic primitives, then `btrfs_update_global_block_rsv()`, then `btrfs_use_block_rsv()`. That sequence explains both the model and the policy exceptions.
