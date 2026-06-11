# Research: sources/bpf-next/kernel/locking/lockdep_internals.h

Source group: `group-003920-692d805656d2`
Grouped report: `Docs/researches/groups/group-003920-692d805656d2_research.md`

## `sources/bpf-next/kernel/locking/lockdep_internals.h`
- Purpose: internal shared definitions for lockdep core and `/proc` reporting: usage-bit encodings, aggregate bitmasks, sizing constants, exported counters, and debug-stat helpers.
- Important symbols/config: `enum lock_usage_bit` expands from `lockdep_states.h`; `LOCK_USAGE_READ_MASK`, `LOCK_USAGE_DIR_MASK`, and `LOCK_USAGE_STATE_MASK` define the bit layout. `LOCKF_*` masks are generated in parallel and collapsed into `LOCKF_ENABLED_IRQ[_READ]`, `LOCKF_USED_IN_IRQ[_READ]`, and `_ALL` helpers.
- Capacity configuration: `CONFIG_LOCKDEP_SMALL` shrinks `MAX_LOCKDEP_ENTRIES`, `MAX_LOCKDEP_CHAINS_BITS`, `MAX_STACK_TRACE_ENTRIES`, and `STACK_TRACE_HASH_SIZE`; otherwise sizes come from `CONFIG_LOCKDEP_*` Kconfig values. `MAX_LOCKDEP_CHAIN_HLOCKS` is derived from chain count and `AVG_LOCKDEP_CHAIN_DEPTH`.
- Dependencies/integration: exposes globals such as `lock_classes[]`, `lock_classes_in_use[]`, counts for classes/chains/stack traces, and query helpers like `lockdep_count_forward_deps()`, `lock_chain_get_class()`, `lockdep_next_lockchain()`. `LOCK_USAGE_CHARS` depends on `XXX_LOCK_USAGE_STATES` from `include/linux/lockdep.h`, as noted in the comment.
- Debug/stat support: under `CONFIG_DEBUG_LOCKDEP`, `struct lockdep_stats` provides per-CPU counters for chain-cache hits/misses, IRQ transitions, redundancy/cycle checks, and per-class operation counts. Macros `debug_atomic_inc/dec/read` aggregate them without central contention.
- Risks/study notes: this header hard-codes several cross-file invariants. The `static_assert(LOCK_TRACE_STATES == LOCK_USAGE_STATES)` and `LOCK_USAGE_CHARS` comment show tight coupling to external lockdep definitions; adding a new state requires synchronized updates.
