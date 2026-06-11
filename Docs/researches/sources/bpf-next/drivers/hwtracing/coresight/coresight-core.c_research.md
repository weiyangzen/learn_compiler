# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-core.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-core.c`
- Purpose: CoreSight bus/core framework: device registration, topology linking, path building, path enable/disable sequencing, default sink selection, claim-tag handling, runtime refs, panic sync, and shared helper APIs.
- Important symbols: global `coresight_mutex`; per-CPU default sink storage `csdev_sink`; `struct coresight_node` for path lists; claim helpers `coresight_claim_device*`/`coresight_disclaim_device*`; path APIs `coresight_build_path()`, `coresight_enable_path()`, `coresight_disable_path()`, `coresight_release_path()`.
- Integration role: every driver here plugs into `coresight_register()`/`coresight_unregister()`. Helper devices are modeled as out-connections and enabled adjacent to normal path elements. Config syscfg is started in module init via `cscfg_init()`.
- Dependencies: uses the CoreSight bus type, ETM perf glue, syscfg layer, trace ID allocator, PM runtime, sysfs link creation, ACPI/OF-fwnode connection resolution, and optional CTI association callbacks.
- Risks/study notes: `_coresight_build_path()` grabs runtime/module refs per traversed device and returns `-ENOMEM` after successful recursive discovery without local rollback in that frame, so caller behavior matters; helper enable/disable ordering is intentionally asymmetric; default sink caching must be cleared on sink removal, which `coresight_clear_default_sink()` handles.
