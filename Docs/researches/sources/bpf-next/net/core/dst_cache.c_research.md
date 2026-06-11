# Research: sources/bpf-next/net/core/dst_cache.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dst_cache.c`
- Purpose: per-CPU cache of resolved `dst_entry` objects plus cached source addresses for fast reuse in softirq context.
- Data model: each per-CPU `dst_cache_pcpu` stores `refresh_ts`, cached `dst`, a `local_lock_t bh_lock`, a `cookie`, and either IPv4 or IPv6 source address state.
- Core logic: `dst_cache_per_cpu_get()` validates refresh age against `dst_cache->reset_ts`, checks obsolescence via `dst->ops->check()` and the cached cookie, drops stale entries, and returns a held reference on success.
- Public API: `dst_cache_get()`, `dst_cache_get_ip4()`, `dst_cache_set_ip4()`, and IPv6 equivalents when enabled; `dst_cache_init()`, `dst_cache_destroy()`, and `dst_cache_reset_now()`.
- Integration role: lightweight helper used by callers that repeatedly route from softirq/BH context and want per-CPU reuse without global contention.
- Dependencies/config: always uses per-CPU allocation and `local_lock`; IPv6 helpers are gated by `CONFIG_IPV6`. The code expects softirq context for get/set paths (`DEBUG_NET_WARN_ON_ONCE(!in_softirq())`).
- Risks/study notes: refresh invalidation is timestamp-based plus dst-cookie-based. Callers outside softirq/BH context would violate assumptions. `dst_cache_reset_now()` eagerly drops all per-CPU cached refs, while ordinary `dst_cache_reset()` only invalidates via timestamp.
