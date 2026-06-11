# Research: sources/bpf-next/include/linux/blockgroup_lock.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blockgroup_lock.h`
Purpose: simple hashed per-blockgroup spinlock facility used by ext2/ext3-style block-group metadata paths.

Important symbols/configuration: `NR_BG_LOCKS` scales with CPU count under `CONFIG_SMP`, each lock is cacheline-aligned via `struct bgl_lock`, `struct blockgroup_lock` is just an array of them, `bgl_lock_init()` initializes all spinlocks, and `bgl_lock_ptr()` hashes `block_group` with `NR_BG_LOCKS - 1`.

Dependencies: `spinlock.h`, `cache.h`, and `ilog2`/`NR_CPUS` via transitive headers/config.

Integration role: low-overhead contention spreading: multiple block groups share a hashed lock set rather than one lock per group or one global lock.

Risks: this is hashing, not one-lock-per-group; unrelated groups can alias and contend. The mask-based lookup assumes `NR_BG_LOCKS` is a power of two, which the macro construction enforces.

Study notes: the implementation is intentionally minimal; the key design choice is cacheline alignment plus bounded lock array sizing.
