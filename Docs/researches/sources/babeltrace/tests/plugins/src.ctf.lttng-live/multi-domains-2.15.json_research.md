# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-2.15.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-2.15.json`
Purpose: session config defining two relay-advertised tracing sessions with the same name/host but different IDs, pointing at `kernel` and `ust` traces under the `2/...` dataset. Important configuration: `name`, `id`, `hostname`, timer/client counts, and one `traces[].path` each; no metadata splitting or beacons. Integration role: consumed by `LttngLiveServer.from_config_file()`, then used by `test_live.py` to validate client-side multi-domain merging and v2.15 listing/attach behavior. Study note: the JSON does not encode protocol version directly; the `2.15` naming is only test selection/context.
