# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_12_ppt.c

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_12_ppt.c`
- Purpose: SMU13.0.12 server/HPC-oriented support layer, extending the shared SMU13.0.6-style backend with newer PMFW feature/message maps, static/system metrics handling, XGMI metadata, FRU extraction, board/system temperature metrics, NPM/system power metrics, and RAS EEPROM accessors.
- Important symbols/configuration: `smu_v13_0_12_feature_mask_map` and `smu_v13_0_12_message_map` define the PMFW ABI; `smu_v13_0_12_setup_driver_pptable()` synthesizes a driver-side PPT from static metrics instead of a traditional board PPTable source; `smu_v13_0_12_get_system_metrics_table()`, `smu_v13_0_12_get_temp_metrics()`, `smu_v13_0_12_get_xcp_metrics()`, and `smu_v13_0_12_get_gpu_metrics()` define the exported telemetry path; `smu_v13_0_12_ras_smu_drv` exposes bad-page/RAS table operations.
- Dependencies: depends on `smu_v13_0_6_*` helpers and capability checks, PMFW schema headers, XGMI helpers, FRU EEPROM support, RAS infrastructure, and cacheable SMU tables/driver tables.
- Integration role: this file is an augmentation layer for newer data-center parts where PMFW tables are richer and multi-instance telemetry matters; it feeds amdgpu UID, FRU, XGMI, temp-metric, and RAS subsystems from SMU-owned data.
- Risks: almost every feature is version/capability gated; temperature/system-metric outputs pack enum sensor IDs into the upper byte of 32-bit values, so consumers must match that ABI exactly; HBM/AID/XCD loops depend on hardware masks being sane; some “current” metrics intentionally report only the first instance.
- Study notes: read `setup_driver_pptable()` first, then `get_system_metrics_table()`, then the temp/XCP/GPU metrics exporters; the RAS EEPROM helper block at the end is a separate integration surface from normal telemetry.
