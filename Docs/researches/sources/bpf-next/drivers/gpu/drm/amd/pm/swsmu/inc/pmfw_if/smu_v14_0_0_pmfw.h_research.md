# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_pmfw.h`
- Purpose: PMFW feature map, firmware header/footer structs, and scratch-register layouts for SMU v14.0.x.
- Important symbols/config: includes `smu14_driver_if_v14_0_0.h`; 63 feature bits; `SMU_Firmware_Header` and `SMU14_Firmware_Footer`; `FwStatus_t` and `FwStatus_t_v14_0_1` for two scratch-layout variants.
- Dependencies: explicit dependency on SMU14 driver-if header; packed bitfield/register layout.
- Integration role: bridges firmware image metadata, feature enablement, and live scratch-register decoding for SMU14 PMFW.
- Risks: comments explicitly note per-subversion meaning changes (`FEATURE_RESERVED1_BIT`, `FEATURE_GFX_DEM_BIT`, `FEATURE_PCC_BIT` differ between v14_0_0 and v14_0_1). `FwStatus_t_v14_0_1` is not layout-compatible with `FwStatus_t`.
- Study notes: this header is version-fragile even within v14.0.x. Treat subversion selection as part of the ABI, not a minor detail.
