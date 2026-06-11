# Research: sources/bpf-next/drivers/md/dm-cache-policy-internal.h

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-policy-internal.h`
- Purpose: internal convenience layer around `struct dm_cache_policy` plus small shared utilities for policy implementations and callers.
- Important symbols/configuration: inline wrappers such as `policy_lookup_with_work()`, `policy_get_background_work()`, `policy_set_dirty()`, `policy_tick()`, `policy_emit_config_values()`, `policy_allow_migrations()`; bitset helpers `bitset_size_in_bytes()`, `alloc_bitset()`, `clear_bitset()`, `free_bitset()`; declarations for policy factory/registry helpers.
- Dependencies: `dm-cache-policy.h`, `vmalloc`.
- Integration role: centralizes NULL-safe fallback behavior so the rest of DM cache code can treat optional policy methods uniformly. It also exposes the creation/lookup/destroy entry points implemented in `dm-cache-policy.c`.
- Risks: default fallbacks can hide partially implemented policies. `policy_emit_config_values()` emits `"0 "` when no callback exists, which is protocol-sensitive. Bitset allocation uses `vzalloc()`, so very large bitsets can become a memory-pressure point.
- Study notes: `policy_lookup_with_work()` is the most important fallback; it allows older policies to work even if they cannot return immediate migration work objects.
