# Research: sources/bpf-next/drivers/s390/scsi/zfcp_diag.c

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_diag.c`
- Purpose: implements a small cached-diagnostics layer for per-adapter port/config exchange data, with freshness checks and serialized on-demand refresh.
- Important symbols/configuration: `zfcp_diag_adapter_setup()` allocates `adapter->diagnostics` and initializes both cache headers with `max_age = 5s`; `zfcp_diag_update_xdata()` updates a cache atomically and rejects stale-in-time writes; `zfcp_diag_update_buffer_limited()` is the public rate-limited refresh entry.
- Dependencies: depends on `zfcp_diag.h` data definitions, `zfcp_def.h` for `zfcp_adapter`, and synchronous FSF helpers `zfcp_fsf_exchange_port_data_sync()` / `zfcp_fsf_exchange_config_data_sync()` for data collection.
- Integration role: bridges synchronous readers and asynchronous FSF handlers: callers request a fresh cache, while actual successful exchange handlers in `zfcp_fsf.c` populate the stored data via `zfcp_diag_update_xdata()`.
- Risks: the refresh path intentionally drops `hdr->access_lock` around `buffer_update()` because the FSF exchange sleeps; callers must tolerate `-EAGAIN` as “another thread updated/won the race” and `-EINTR` if the interruptible wait was interrupted.
- Study notes: freshness is based on `jiffies_to_msecs(now - hdr->timestamp) < diag->max_age`; the special-case first timestamp initialization guarantees the first access forces a refresh.
