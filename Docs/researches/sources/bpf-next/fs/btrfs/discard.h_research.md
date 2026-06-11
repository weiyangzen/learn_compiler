# Research: sources/bpf-next/fs/btrfs/discard.h

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/discard.h`
- Purpose: public interface and constants for the async discard subsystem.
- Important configuration:
  - `BTRFS_ASYNC_DISCARD_DEFAULT_MAX_SIZE`, `BTRFS_ASYNC_DISCARD_MAX_FILTER`, `BTRFS_ASYNC_DISCARD_MIN_FILTER` expose discard sizing policy shared with implementation.
- Exported operations:
  - Queue/control: `btrfs_discard_cancel_work()`, `btrfs_discard_queue_work()`, `btrfs_discard_schedule_work()`.
  - Metrics/tuning: `btrfs_discard_calc_delay()`, `btrfs_discard_update_discardable()`, `btrfs_discard_check_filter()`.
  - Lifecycle: `btrfs_discard_punt_unused_bgs_list()`, `btrfs_discard_resume()`, `btrfs_discard_stop()`, `btrfs_discard_init()`, `btrfs_discard_cleanup()`.
- Dependencies:
  - Forward-declares `btrfs_fs_info`, `btrfs_discard_ctl`, `btrfs_block_group`; relies on definitions elsewhere.
- Integration role:
  - Consumers such as mount/unmount code in `disk-io.c` use this header to initialize, resume, and stop async discard.
- Risks:
  - Header exposes lifecycle entry points but not invariants; callers must obey mount-state and block-group eligibility rules implemented in `discard.c`.
- Study notes:
  - Minimal API surface; most semantics live in `discard.c` comments and block-group/discard control structs outside this prompt.
