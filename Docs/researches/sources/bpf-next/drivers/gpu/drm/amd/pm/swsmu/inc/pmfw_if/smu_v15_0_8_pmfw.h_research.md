# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_8_pmfw.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_8_pmfw.h`
Purpose: PMFW ABI header for SMU 15.0.8, defining feature IDs, clock/link enumerations, and packed telemetry/static-data layouts exchanged with firmware. Important symbols are `FEATURE_ID_*`, `*_TABLE_VERSION`, `MetricsTable_t`, `SystemMetricsTable_t`, `VfMetricsTable_t`, `FRUProductInfo_t`, and `StaticMetricsTable_t`; dependencies are plain integer/kernel types and compiler packing/alignment rules. Integration role is binary contract definition for metrics/table transfers; main risk is ABI breakage from field/order/packing changes, plus many array sizes/count constants must stay synchronized with firmware expectations.
