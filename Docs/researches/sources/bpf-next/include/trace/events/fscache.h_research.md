# Research: sources/bpf-next/include/trace/events/fscache.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fscache.h`
- Purpose: FS-Cache tracing for object lifetime, refcounts, active/access counts, acquire/relinquish/invalidate/resize flows, with compact symbolic state codes.
- Important symbols/config: local enums `fscache_*_trace` plus macro tables `fscache_cache_traces`, `fscache_volume_traces`, `fscache_cookie_traces`, `fscache_active_traces`, `fscache_access_traces`; events mostly log debug IDs and ref/access counters rather than pointers.
- Dependencies/integration: depends on `struct fscache_cookie` and volume/cache internals exposed via `linux/fscache.h`; integrates with FS-Cache internal refcounting and workqueue/state-machine paths.
- Risks/study notes: symbolic tables are the main readability layer and must stay synchronized with enum additions; output is intentionally terse, so understanding requires mapping IDs across events. Study cookie/volume/cache lifetimes separately, then access vs active count semantics.
