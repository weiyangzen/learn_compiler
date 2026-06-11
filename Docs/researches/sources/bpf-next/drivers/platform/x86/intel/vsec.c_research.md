# Research: sources/bpf-next/drivers/platform/x86/intel/vsec.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/vsec.c`
Purpose: PCI/auxbus discovery layer for Intel VSEC/DVSEC capabilities, turning capability tables into auxiliary devices for telemetry, watcher, crashlog, SDSI, TPMI, and discovery consumers. Important symbols: `intel_vsec_add_aux()`, `intel_vsec_add_dev()`, `intel_vsec_register_device()`, `vsec_priv` dependency state, feature dependency metadata, `auxdev_array`/IDA allocation, and PCI error-recovery handlers that rebuild aux devices after slot reset. Dependencies/integration: depends on PCI config-space parsing, `intel_vsec_platform_info` tables, optional device links between suppliers/consumers, exported registration APIs for non-PCI users, and consumers built under feature-specific Kconfig options. Risks/study notes: dependency resolution is stateful and skips missing suppliers after a second pass; `intel_vsec_get_features()` treats `intel_vsec_walk_header()` as a boolean even though it returns `0` on success, so the `VSEC_QUIRK_NO_DVSEC` fallback path looks suspicious; resource ranges are prevalidated with `request_mem_region()` but actual ownership is deferred to child drivers.
