# Research: sources/bpf-next/drivers/interconnect/core.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/core.c`
- Purpose: framework core for provider registration, node/path lifecycle, DT lookup, request aggregation, constraint application, sync-state handling, and debugfs summaries/graph output.
- Important symbols/configuration: global registries `icc_idr`, `icc_providers`, locks `icc_lock`/`icc_bw_lock`; BFS-like `path_find()` builds `reverse` links then `path_init()` creates per-node `icc_req`s; `aggregate_requests()` delegates policy to provider callbacks with boot-time `init_avg/init_peak` floor until `synced_state`; `icc_set_bw()` updates all reqs, aggregates per node, applies provider `set()`, then rolls back on failure.
- Dependencies/integration: integrates DT parsing (`of_parse_phandle_with_args`, provider `xlate`/`xlate_extended`), debugfs, devres, tracepoints, and provider callbacks (`aggregate`, `set`, `get_bw`, `pre_aggregate`, `inter_set`). Everything else in this directory hangs off these exported symbols.
- Risks/study notes: lock ordering is important (`icc_lock` vs `icc_bw_lock`); provider callbacks run under framework locks in some paths. `path_find()` reuses mutable per-node traversal fields (`reverse`, `is_traversed`), so understanding concurrency assumptions matters. `of_icc_get_by_index()` returns `NULL` when `interconnects` is absent but `ERR_PTR()` on real failure, so consumers must distinguish the two.
