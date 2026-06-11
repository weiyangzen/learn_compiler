# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-sysfs.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-sysfs.c`
- Purpose: generic CoreSight sysfs control layer for enabling sources/sinks, exposing labels, simple register attributes, and creating topology links under sysfs.
- Important symbols: simple read helpers `coresight_simple_show32()` / `coresight_simple_show_pair()`, sysfs path control `coresight_enable_sysfs()` / `coresight_disable_sysfs()`, source validation helper, sink/source `enable_*` attributes, per-type `device_type` table, connection-group helpers (`coresight_create_conns_sysfs_group`, `coresight_add_sysfs_link`, `coresight_make_links`, `coresight_remove_links`), and storage for sysfs-managed paths (`per_cpu(tracer_path)`, `path_idr`).
- Dependencies: global `coresight_mutex`, CoreSight path-building/enabling APIs, PM runtime, firmware-property helpers, IDR, per-CPU storage, and source/sink/link device model types.
- Integration role: this is the user-facing sysfs orchestration layer. It serializes source enable/disable, finds an activated sink, builds a path, assigns a trace ID, and remembers the path either per CPU or by hashed device name depending on source subtype.
- Risks: software/TPDM/other sources use a hash of device name as IDR key, so uniqueness depends on hash choice and `idr_alloc_u32` exact-key behavior; source refcounting and mode transitions assume all sysfs callers are serialized by `coresight_mutex`.
- Study notes: enabled sinks are not auto-selected here; sysfs tracing requires a sink device with `sysfs_sink_activated` already set somewhere along the graph.
