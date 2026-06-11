# Research: sources/bpf-next/drivers/md/dm-mpath.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-mpath.c`
- Purpose: full DM multipath target implementing path-group selection, path failure/reinstatement, queue-if-no-path, optional SCSI device-handler activation, and both bio-based and request-based mapping.
- Important symbols: `struct pgpath`, `struct priority_group`, `struct multipath`, `struct dm_mpath_io`; state flags like `MPATHF_QUEUE_IO`, `MPATHF_QUEUE_IF_NO_PATH`, `MPATHF_PG_INIT_REQUIRED`; parser helpers for features, hardware handlers, selectors, PGs, and paths.
- Behavior/integration: selection flows through `choose_pgpath()` and selector callbacks from `dm-path-selector`; request-based I/O uses `multipath_clone_and_map()`, bio-based uses `multipath_map_bio()` and queued bio replay; failure handling routes through `fail_path()`, `reinstate_path()`, `pg_init_done()`, and timed `queue_if_no_path_timeout_secs`.
- Risks/study notes: this file is concurrency-heavy: multiple workqueues, timers, waitqueues, lock-protected flags, delayed PG switching during probing, and split logic for rq vs bio mode. Good study path is parse/construct first, then mapping path, then failover/recovery path, then admin/message/ioctl/status paths.
