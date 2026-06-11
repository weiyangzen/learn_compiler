# Research: sources/bpf-next/drivers/md/dm-bio-prison-v1.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-bio-prison-v1.c`
- Purpose: Original DM bio-prison implementation plus deferred-set machinery. It serializes/confines bios by keyed block ranges and allows later release/error propagation; deferred sets gate work until earlier references drain.
- Important symbols/configuration: `struct dm_bio_prison` shards cells across hashed `prison_region`s, each with an RB-tree and spinlock. `cmp_keys()` defines overlap semantics for `dm_cell_key`. `dm_bio_detain()` inserts or joins a cell; `dm_cell_release*()` and `dm_cell_error()` release queued bios. Deferred work uses `struct dm_deferred_set`, ring-like `entries[64]`, and `__sweep()`.
- Dependencies/integration: Depends on `dm.h`, both v1/v2 headers, mempools, RB-trees, bio lists, and hashed lock helpers from DM core. Exports many GPL symbols used by thin provisioning or snapshot-style targets.
- Risks: Correctness depends on range validity and overlap ordering in `cmp_keys()`. Deferred-set behavior is subtle: `current_entry` and `sweeper` form a moving window, and work deferral depends on count transitions. Locking is spinlock-based and IRQ-safe, so callers must avoid sleeping assumptions.
- Study notes: The prison abstraction is “keyed wait queue by overlapping block range.” The deferred-set abstraction is separate and solves ordering of follow-on work, not bio detention itself.
