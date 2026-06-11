# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_pmfw.h`
- Purpose: SMU15 PMFW feature bitmap, firmware image metadata structs, and scratch-register layout.
- Important symbols/config: includes `smu15_driver_if_v15_0_0.h`; 64 feature bits including `FEATURE_NPU_DPM_BIT`, `FEATURE_DS_DACCCLK_BIT`, `FEATURE_DACCCLK_DPM_BIT`, `FEATURE_MMHUB_PG_BIT`; `SMU_Firmware_Header`, `SMU_Firmware_Footer`; `FwStatus_t` adds `Ccx2CpuOff`, `DcnIps2Status`, and third PC6-exit pending bit.
- Dependencies: explicit dependency on the SMU15 driver-if header; packed bitfield/register layout.
- Integration role: status/feature/image ABI for the newest PMFW generation in this subset.
- Risks: close visual similarity to SMU14 can hide meaningful additions around NPU and extra CCX state. Bitfield consumers must match this exact generation because field packing changed again.
- Study notes: the scratch layout shows scaling to more CPU complexes and new DCN/NPU-related power state tracking.
