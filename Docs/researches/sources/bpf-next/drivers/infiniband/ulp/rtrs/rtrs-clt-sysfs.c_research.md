# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-sysfs.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-sysfs.c`
- Purpose: sysfs surface for RTRS client session/path management and stats objects.
- Important symbols/configuration: device attrs `max_reconnect_attempts`, `mpath_policy`, `add_path`; per-path kobject attrs `state`, `reconnect`, `disconnect`, `remove_path`, `hca_name`, `hca_port`, `src_addr`, `dst_addr`, `cur_latency`; stats groups generated through `STAT_ATTR(...)`.
- Dependencies: uses RTRS helpers from `rtrs-pri.h`, `rtrs-clt.h`, `rtrs-log.h`; depends on path/session objects owning kobjects and stats structures; address parsing/formatting uses `rtrs_addr_to_sockaddr()`, `rtrs_addr_to_str()`, `sockaddr_to_str()`.
- Integration role: allows runtime policy changes and path lifecycle actions from userspace, and wires path/stats lifetime to kobject release callbacks (`free_path`, `free_percpu`, `kfree`).
- Risks and study notes: path/stat kobject creation is multi-step and carefully unwound on failure; review `rtrs_clt_create_path_files()` and `rtrs_clt_destroy_path_files()` together. `mpath_policy_store()` accepts both numeric and string aliases, with manual newline trimming to distinguish short forms.
