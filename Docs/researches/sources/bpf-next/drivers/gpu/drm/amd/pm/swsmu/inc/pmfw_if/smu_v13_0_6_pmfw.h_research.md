# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_pmfw.h`
- Purpose: metrics and feature definitions for SMU v13.0.6-class server/HPC devices, including multiple metrics table variants.
- Important symbols/config: `FEATURE_LIST_e`; `PCIE_LINK_SPEED_INDEX_TABLE_e`; `GFX_GUARDBAND_e`; `SMU_METRICS_TABLE_VERSION 0x11`; three metrics structs `MetricsTableV0_t`, `MetricsTableV1_t`, `MetricsTableV2_t`; `VfMetricsTable_t`; `StaticMetricsTable_t`.
- Dependencies: standalone, using packed/aligned attributes.
- Integration role: telemetry schema for several related ASIC families; variant-specific structs capture dGPU/APU and later v13.0.12 differences.
- Risks: same header serves multiple wire layouts, so the version/variant decision cannot be inferred from type names alone. Arrays differ materially between V0/V1/V2; host parsers must bind the exact table version before casting.
- Study notes: read from oldest to newest variant and note which fields disappear or move. This header is mainly about metrics ABI evolution, not PM control.
