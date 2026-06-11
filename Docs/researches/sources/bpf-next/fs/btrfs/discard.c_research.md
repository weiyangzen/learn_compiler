# Research: sources/bpf-next/fs/btrfs/discard.c

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/discard.c`
- Purpose: implements Btrfs async discard/TRIM for free space outside transaction commit, using delayed work plus multiple block-group queues to rate-limit and prioritize trims.
- Core configuration:
  - `BTRFS_DISCARD_DELAY` and `BTRFS_DISCARD_UNUSED_DELAY` defer trimming to favor block reuse.
  - `BTRFS_DISCARD_MIN_DELAY_MSEC`, `BTRFS_DISCARD_MAX_DELAY_MSEC`, `BTRFS_DISCARD_MAX_IOPS` bound scheduling.
  - `discard_minlen[]` defines queue-specific minimum discard sizes; index `0` is special for unused/full-free groups.
- Important symbols:
  - Queue/list management: `__add_to_discard_list()`, `add_to_discard_unused_list()`, `remove_from_discard_list()`, `find_next_block_group()`, `peek_discard_list()`.
  - Execution/scheduling: `btrfs_discard_queue_work()`, `__btrfs_discard_schedule_work()`, `btrfs_discard_workfn()`, `btrfs_discard_calc_delay()`.
  - Lifecycle: `btrfs_discard_resume()`, `btrfs_discard_stop()`, `btrfs_discard_init()`, `btrfs_discard_cleanup()`.
- Dependencies:
  - Heavily tied to `struct btrfs_discard_ctl`/`struct btrfs_block_group` state from `ctree.h`, `block-group.h`, `fs.h`.
  - Invokes trim helpers from free-space/block-group code: `btrfs_trim_block_group_extents()`, `btrfs_trim_block_group_bitmaps()`, `btrfs_trim_fully_remapped_block_group()`, `btrfs_mark_bg_unused()`.
  - Uses workqueues, atomics, list APIs, spinlocks, and filesystem flags like `BTRFS_FS_DISCARD_RUNNING`.
- Integration role:
  - `disk-io.c` enables the subsystem through `btrfs_discard_init()` during fs setup and `btrfs_discard_resume()` on successful RW mount; cleanup runs during unmount.
  - Acts as the async path replacing/supplementing synchronous transaction-commit trimming and also intercepts `unused_bgs` handling.
- Risks:
  - Lock/refcount correctness is critical: block groups are pinned/unpinned across queue transitions and active work.
  - `peek_discard_list()` has explicit infinite-loop avoidance when a formerly-unused block group becomes non-empty.
  - Discard state is intentionally approximate for bitmaps; comments note possible overtrimming due to coarse “trimmed” state.
  - Mixed block groups are explicitly unsupported.
- Study notes:
  - The discard state machine matters more than individual helpers: `RESET_CURSOR -> EXTENTS -> BITMAPS` or `FULLY_REMAPPED`.
  - Rate limiting combines fixed delay, IOPS-derived delay, bytes/sec delay, and block-group eligibility time.
  - Empty/remapped block groups follow a distinct unused-list path before finally entering `unused_bgs`.
