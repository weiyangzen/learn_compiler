# Research: sources/bpf-next/drivers/interconnect/debugfs-client.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/debugfs-client.c`
- Purpose: optional write-enabled debugfs test client for manually creating paths and issuing votes; compiled out by default via `#undef INTERCONNECT_ALLOW_WRITE_DEBUGFS`.
- Important symbols/configuration: global mutable state for `src_node`, `dst_node`, `avg_bw`, `peak_bw`, `tag`, `cur_path`; `icc_get_set()` looks up or reuses cached paths in `debugfs_paths`; `icc_commit_set()` applies tag and bandwidth to `cur_path`.
- Dependencies/integration: depends on the core `icc_get()`, `icc_set_tag()`, `icc_set_bw()`, `icc_put()` APIs and a synthetic `platform_device` used as the requesting device.
- Risks/study notes: intentionally unsafe interface; source comments explicitly avoid exposing a normal Kconfig switch. Memory/path cache lifetime is process-global and never visibly torn down here; RCU only protects string pointer reads, while most lifetime management relies on `debugfs_lock`.
