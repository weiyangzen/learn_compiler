# Research: sources/bpf-next/drivers/md/dm-cache-policy-smq.c

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-policy-smq.c`
- Purpose: implementation of the `smq` cache policy and its aliases `mq`, `cleaner`, and `default`. It uses stochastic multi-queue aging plus a hotspot tracker to decide promotions, demotions, and writebacks.
- Important symbols/configuration: `struct smq_policy`; compact indexed `struct entry`; queue machinery (`entry_space`, `ilist`, `queue`, `entry_alloc`, `smq_hash_table`); constants `NR_HOTSPOT_LEVELS`, `NR_CACHE_LEVELS`, `WRITEBACK_PERIOD`, `DEMOTE_PERIOD`, `HOTSPOT_UPDATE_PERIOD`, `CACHE_UPDATE_PERIOD`, `CLEAN_TARGET`, `FREE_TARGET`. `background_tracker` is used for queued policy work.
- Dependencies: background tracker, policy internal/public headers, kernel hash/jiffies/math/memory APIs, DM logging, module registration.
- Integration role: plugin implementation behind the abstract policy interface. `lookup()` / `lookup_with_work()` serve cache-hit/miss decisions, `get_background_work()` emits queued migrations/writebacks, `complete_background_work()` reconciles queue/hash/allocator state, and module init registers four policy names.
- Risks: this file is very stateful. Entry state spans queue membership, hash presence, allocation ownership, `dirty`, sentinel status, and `pending_work`, all protected by one spinlock. Sentinel-based queue scheduling is compact but hard to reason about. `btracker_work_cache` is external. Visible algorithm concern: `update_promote_levels()` sets `threshold_level = max(threshold_level, NR_HOTSPOT_LEVELS)`, which appears to force `read_promote_level` and `write_promote_level` to zero; that would make promotion extremely permissive and looks suspicious.
- Study notes: hotspot tracking uses larger “hotspot blocks” than cache blocks, so misses train promotion decisions at coarser granularity. Hit bitsets intentionally suppress repeated promotion/level bumps within a tick. `mq` is now effectively an alias to `smq`; its old tunables are accepted only for compatibility and explicitly do nothing.
