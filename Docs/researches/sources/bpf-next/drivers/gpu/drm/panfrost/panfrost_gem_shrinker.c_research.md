# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem_shrinker.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem_shrinker.c`
- Purpose: Memory-reclaim integration for purgeable Panfrost GEM shmem objects.
- Important symbols/config: shrinker `count` walks `pfdev->shrinker_list`; `panfrost_gem_purge()` refuses in-use BOs, tears down GPU mappings under locks, and purges shmem pages; `scan` logs reclaimed bytes rate-limited.
- Dependencies/integration/risks/study: depends on GEM madvise state and MMU unmapping; risk is lock contention/order across shrinker, BO mappings, and reservation locks, though the code uses `trylock`/`SHRINK_STOP` to avoid deadlocks.
