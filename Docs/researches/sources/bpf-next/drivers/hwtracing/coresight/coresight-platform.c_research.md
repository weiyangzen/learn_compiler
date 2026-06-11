# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-platform.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-platform.c`
- Purpose: firmware-topology parser and connection builder for CoreSight devices across DT and ACPI.
- Important symbols: connection constructors `coresight_add_out_conn()` and `coresight_add_in_conn()`, device lookup helpers `coresight_find_device_by_fwnode()` / `coresight_find_csdev_by_fwnode()`, DT parsing path `of_get_coresight_platform_data()`, ACPI graph parsing path `acpi_get_coresight_platform_data()`, and public entrypoints `coresight_get_cpu()`, `coresight_get_static_trace_id()`, `coresight_get_platform_data()`.
- Dependencies: OF graph APIs, ACPI `_DSD` parsing, AMBA/platform/CoreSight buses, fwnode references, and later cleanup via `coresight_release_platform_data()`.
- Integration role: this file turns firmware graph description into `coresight_platform_data` arrays used by every CoreSight driver during probe. It also handles source-side CPU affinity and optional `filter-source` references.
- Risks: output-port uniqueness is enforced only by `src_port`; connection array growth increments `nr_outconns`/`nr_inconns` before realloc succeeds; ACPI parsing is strict and returns `-EPROBE_DEFER` if remote devices are not yet present.
- Study notes: DT legacy bindings are still supported but warned; ACPI support expects a single CoreSight graph and encodes link direction explicitly, unlike DT’s endpoint orientation.
