# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_vangogh.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_vangogh.h`
- Compact driver/firmware interface for Van Gogh-class SMU13 APUs, centered on display clocks, watermarks, custom DPM tuning, clock tables, metrics, and ISP tile power-gating masks.
- Important symbols: `SMU13_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClocks_t`; `SmuMetrics_legacy_t`, `SmuMetricsTable_t`, and aggregate `SmuMetrics_t`; workload bits and `TABLE_*` identifiers. `FloatInIntFormat_t` carries fixed-point-like values with an explicit fractional-bit count.
- Dependencies/integration: comments show intended callers by table (`BIOS`, `DAL through VBIOS`, driver, tools). `WM_*` and `CUSTOM_DPM_SETTING_*` enums are index contracts for table consumers.
- Risks: there is no explicit packing pragma or size assertion, so interoperability assumes identical compiler layout on both sides. Metrics exist in multiple formats, and “legacy” versus current layouts differ in core-count and residency fields.
- Study notes: this header is much smaller than the discrete-GPU PMFW headers; the main ABI surfaces are watermarks, `DpmClocks_t`, and metrics, not a monolithic PP table.
