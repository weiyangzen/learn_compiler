# Research: sources/bpf-next/include/linux/sunrpc/cache.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/cache.h`
Purpose: generic cache framework used by SUNRPC auth/mapping code, including cache entries, lookup/update plumbing, deferred requests, and userland upcall channel support. Important symbols/config: `struct cache_head`, `struct cache_detail`, `struct cache_req`, `struct cache_deferred_req`, flag bits `CACHE_VALID/NEGATIVE/PENDING/CLEANED`, lookup/update APIs, and parse helpers like `qword_get()`/`get_uint()`. Dependencies/integration: depends on krefs, procfs/pipefs-facing file ops, wait queues, and time conversion helpers; cache owners provide match/init/update/upcall logic. Risks/study notes: concurrency around hash tables, queues, and deferred wakeups is subtle; expiry is expressed in “seconds since boot” and converted back to wallclock; cache owners must implement put/update semantics correctly to avoid stale or leaked entries.
