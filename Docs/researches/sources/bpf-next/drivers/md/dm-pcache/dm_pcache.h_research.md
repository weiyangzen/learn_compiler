# Research: sources/bpf-next/drivers/md/dm-pcache/dm_pcache.h

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/dm_pcache.h`
- Purpose: shared public header for the `dm-pcache` target, defining the main target object, request object, state helpers, and logging wrappers.
- Important symbols: `struct dm_pcache` embeds `pcache_cache_dev`, `pcache_backing_dev`, `pcache_cache`, parsed options, deferred-request list/workqueue state, and inflight accounting; `struct pcache_request` carries per-bio offset/length/refcount/status; `pcache_is_stopping()` gates background work.
- Dependencies: requires device-mapper types and the embedded cache/backing/cache_dev structure definitions from other local headers.
- Integration role: glue layer that lets submodules recover the parent target via `CACHE_DEV_TO_PCACHE`, `BACKING_DEV_TO_PCACHE`, and `CACHE_TO_PCACHE`, and gives all submodules a common request/logging contract.
- Risks: state is only two-valued (`RUNNING`/`STOPPING`), so callers must not assume finer-grained lifecycle states. Logging macros dereference `pcache->ti->table->md->name`, so they require a fully initialized target.
- Study notes: this header shows the ownership model clearly: a DM target owns both storage endpoints and one cache instance, while bios are wrapped into refcounted `pcache_request`s.
