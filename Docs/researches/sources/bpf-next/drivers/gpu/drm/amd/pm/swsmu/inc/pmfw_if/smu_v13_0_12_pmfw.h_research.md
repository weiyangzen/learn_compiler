# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_pmfw.h`
- Purpose: large PMFW-side metrics/feature/schema header for SMU v13.0.12, aimed at multi-die/server-class GPUs.
- Important symbols/config: many cardinality constants; `FEATURE_LIST_e`; temperature and power index enums; `MetricsTable_t`, `SystemMetricsTable_t`, `VfMetricsTable_t`, `StaticMetricsTable_t`; FRU strings via `FRUProductInfo_t`; metrics version macros `0x15` and `0x1`.
- Dependencies: standalone, with packed/aligned struct attributes instead of includes.
- Integration role: defines host-readable runtime telemetry, system telemetry, VF telemetry, and static asset identity data for advanced devices.
- Risks: versioned metrics tables are explicit ABI. Several arrays are large and index-heavy (`JpegBusy[40]`, per-XCD arrays, temperature slot enums); consumers must key off version macros rather than hardcoding offsets. Packed/aligned attributes mean padding is intentional.
- Study notes: start with the enums for temp/power slot meaning, then map them to the metrics tables. `StaticMetricsTable_t` is effectively inventory/limits metadata; `MetricsTable_t` is live telemetry.
