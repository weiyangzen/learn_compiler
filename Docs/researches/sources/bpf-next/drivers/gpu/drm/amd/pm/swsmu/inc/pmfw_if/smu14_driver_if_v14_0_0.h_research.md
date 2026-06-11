# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0_0.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0_0.h`
- Purpose: lighter SMU14 interface for an APU-style PMFW path, centered on display clocks, watermarks, custom DPM tuning, DPM clock tables, and a compact metrics table.
- Important symbols/config: `FloatInIntFormat_t`; `Watermarks_t` with `WM_SOCCLK`/`WM_DCFCLK`; `CustomDpmSettings_t`; `DpmClocks_t` and versioned `DpmClocks_t_v14_0_1`; `SmuMetrics_t` exposing CPU/GFX/IPU/DRAM bandwidth and throttle residency counters; `TABLE_*` indices enumerate firmware tables.
- Dependencies: self-contained types only; shares naming patterns with PMFW headers that include it.
- Integration role: host-side schema for table transfers and metrics retrieval on SMU14 PMFW variants that need display watermark programming and custom DPM coefficients instead of the large dGPU PPTable.
- Risks: version drift is explicit via `DpmClocks_t_v14_0_1`; callers must know which struct variant matches firmware. Workload bits differ from larger dGPU interfaces, so reusing masks across generations would be unsafe.
- Study notes: compare `DpmClocks_t` vs `_v14_0_1` first; that shows how VCN0/VCN1 split handling evolved. The `TABLE_*` IDs explain which structs are intended for BIOS, driver, or tools.
