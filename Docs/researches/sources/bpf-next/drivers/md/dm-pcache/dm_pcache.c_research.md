# Research: sources/bpf-next/drivers/md/dm-pcache/dm_pcache.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/dm_pcache.c`
- Purpose: top-level device-mapper target implementation for `pcache`, including constructor/destructor, I/O mapping, deferred request handling, status reporting, and module registration.
- Important symbols: `dm_pcache_ctr()` allocates `struct dm_pcache`, parses args, starts cache/backing/cache-core subsystems, and configures DM target fields; `dm_pcache_map_bio()` wraps each bio in `struct pcache_request`; `pcache_req_put()`/`end_req()` implement refcounted completion and `-EBUSY` deferral; `defered_req_fn()` retries queued requests; `dm_pcache_status()` emits runtime and table state.
- Dependencies: device-mapper core APIs (`dm_get_device`, `dm_register_target`, `dm_per_bio_data`, `DMEMIT`), the local cache/backing/cache_dev subsystems, workqueues, and block-layer bio completion helpers.
- Integration role: coordinates the whole `dm-pcache` stack. It is the public DM target surface and the place where cache-full/backpressure becomes deferred request scheduling instead of direct completion.
- Risks: deferred-request logic depends on `pcache_cache_handle_req()` returning `-EBUSY` only for retryable conditions. Constructor/status have a possible naming mismatch: option parsing accepts `data_crc`, while table status emits `crc`. Shutdown waits only on `inflight_reqs`; any hidden background work must already be drained by subsystem stop functions.
- Study notes: request completion is intentionally multi-stage: cache path may retain references, requeue, or complete inline. The target only supports non-live table loading (`md->map` check).
