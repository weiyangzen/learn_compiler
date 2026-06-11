# Research: sources/bpf-next/include/net/dst_cache.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dst_cache.h`
Purpose: small per-CPU cache for resolved `dst_entry` objects plus source-address side data. Important symbols: `struct dst_cache`, `dst_cache_get*()`, `dst_cache_set_ip4()`, `dst_cache_set_ip6()`, `dst_cache_reset()`, `dst_cache_reset_now()`, init/destroy. Dependencies/integration: used by tunnels and similar transmit paths that repeatedly reuse a route while local BH is disabled. Risks/study notes: the API assumes BH-disabled callers; `dst_cache_reset()` is lazy and race-tolerant, while `dst_cache_reset_now()` is immediate and requires no concurrent users.
