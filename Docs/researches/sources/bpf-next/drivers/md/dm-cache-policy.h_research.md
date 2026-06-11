# Research: sources/bpf-next/drivers/md/dm-cache-policy.h

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-policy.h`
- Purpose: public interface contract for DM cache policies and policy-type registration.
- Important symbols/configuration: `enum policy_operation`, `struct policy_work`, `struct dm_cache_policy` method table, `CACHE_POLICY_NAME_SIZE`, `CACHE_POLICY_VERSION_SIZE`, and `struct dm_cache_policy_type`.
- Dependencies: block-type wrappers plus `<linux/device-mapper.h>`.
- Integration role: defines what the cache core expects from a policy: non-blocking lookup, background work production/completion, dirty-state notifications, mapping load/invalidate, optional hints/ticks/configuration, and migration gating.
- Risks: semantic requirements are strict but only documented in comments. In particular, `lookup()` must not block, and `complete_background_work()` must receive the exact same `policy_work *` pointer that was issued. Misusing `private` would couple callers to registry internals.
- Study notes: the interface is designed for embedding; policy implementations typically wrap `struct dm_cache_policy` inside a larger private struct and recover it with `container_of()`.
