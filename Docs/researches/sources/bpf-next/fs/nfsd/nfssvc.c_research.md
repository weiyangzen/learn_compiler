# Research: sources/bpf-next/fs/nfsd/nfssvc.c

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfssvc.c`
- Purpose: central runtime/service management for knfsd. It defines supported RPC programs/versions, server startup/shutdown, thread pool scaling, per-netns bring-up, notifier integration, request dispatch, and trivial void XDR helpers.
- Important symbols: global `nfsd_programs[]`, `nfsd_version[]`, `nfsd_mutex`, `nfsd_support_version`, `nfsd_vers`, `nfsd_minorversion`, `nfsd_create_serv`, `nfsd_destroy_serv`, `nfsd_svc`, `nfsd_set_nrthreads`, `nfsd_dispatch`, and the worker thread function `nfsd()`.
- Startup/shutdown model: `nfsd_create_serv()` allocates/binds `svc_serv`, initializes per-netns refcounting and write verifier, and registers address notifiers; `nfsd_startup_net()` starts lockd, file cache, reply cache, and v4 state only after listeners exist; `nfsd_destroy_serv()` tears everything down in reverse.
- Threading: `nfsd_set_nrthreads()` applies pool thread counts with global cap `NFSD_MAXSERVS`; `nfsd()` dynamically kills/spawns threads on `svc_recv()` timeout/`-EBUSY`, using `sp_nrthrmin/max` and `nfsd_mutex`; `nfsd_th_cnt` backs stats/proc output.
- Request dispatch: `nfsd_dispatch()` decodes arguments, publishes stable request state via `rq_status_counter`, integrates the duplicate reply cache (`nfsd_cache_lookup/update`), invokes the procedure handler, encodes replies, and decides reply vs drop behavior.
- Network integration: IPv4/IPv6 address-down notifiers call `svc_age_temp_xprts_now()` to age transports when local addresses vanish. This is protected by `nfsd_notifier_lock` and tied to `nfsd_notifier_refcount`.
- Risks: lifecycle is layered and stateful; failures in partial startup paths must unwind generic and per-netns resources correctly. `nfsd_dispatch()` is performance-critical and concurrency-sensitive because netlink RPC-status dumping reads live `rqstp` fields using the published counters.
- Study notes: this is the runtime spine of the subsystem. If tracing how control operations from `nfsctl.c` affect running service threads and listeners, start here.
