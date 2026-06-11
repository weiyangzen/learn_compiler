# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-sysfs.c

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-sysfs.c`
- Purpose: server sysfs object model for per-session path metadata and stats, including a writable disconnect trigger.
- Important symbols:
  path attrs `hca_name`, `hca_port`, `src_addr`, `dst_addr`, `disconnect`; root-folder helpers `rtrs_srv_create_once_sysfs_root_folders()` / destroy; stats group creation via `STAT_ATTR`.
- Dependencies:
  server-private types from `rtrs-srv.h`, shared logging/helpers from `rtrs-pri.h`/`rtrs-log.h`, generic kobject/device/sysfs APIs.
- Integration role:
  exports runtime observability/control for live server paths. `disconnect_store()` removes its own sysfs file first, then calls `close_path()` to avoid deadlock.
- Risks:
  lifetime management is subtle: root device/kobject folders are reference-counted by `srv->dev_ref`; `kobject_put()` ordering matters. Address labels are slightly counterintuitive: `src_addr_show()` prints `dst_addr`, and `dst_addr_show()` prints `src_addr`, reflecting peer/local naming from server perspective.
- Study notes:
  useful for understanding how a single server session acquires a shared device node with per-path children and nested `stats/`.
