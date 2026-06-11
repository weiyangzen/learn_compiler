# Research: sources/bpf-next/drivers/md/dm-cache-background-tracker.c

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-background-tracker.c`
- Purpose: tracks queued and issued background cache-policy work items, deduplicated by origin block, with per-operation counters and a maximum outstanding-work limit.
- Important symbols/configuration: `struct background_tracker`, `struct bt_work`, atomic counters `pending_promotes/pending_writebacks/pending_demotes`, lists `issued` and `queued`, rb-tree `pending`, and exported APIs `btracker_queue()`, `btracker_issue()`, `btracker_complete()`, `btracker_promotion_already_present()`.
- Dependencies: `dm-cache-background-tracker.h`, `struct policy_work`, external slab `btracker_work_cache`.
- Integration role: mediates between a cache policy deciding work and the core cache target consuming/completing that work. `pwork` support lets a caller get the tracker-owned `policy_work` object immediately.
- Risks: header explicitly says there is no locking; callers must serialize access. `btracker_destroy()` `BUG_ON`s if issued work still exists. The rb-tree ordering is reversed from the usual “smaller goes left” convention, but lookup and insertion use the same comparison, so it is internally consistent.
- Study notes: duplicate work for the same `oblock` is treated as a benign race and rejected with `-EINVAL`, not merged.
