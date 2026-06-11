# Research: sources/bpf-next/drivers/gpu/drm/radeon/vce_v1_0.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/vce_v1_0.c`
- Purpose: VCE v1.0 ring access, firmware signature loading, BO sizing, resume/start/init, and MGCG setup.
- Important symbols/configuration: firmware memory sizing constants; `struct vce_v1_0_fw_signature` describes signed firmware packaging; `vce_v1_0_load_fw()` picks per-chip nonce/signature blocks; `vce_v1_0_enable_mgcg()` and `vce_v1_0_init_cg()` program clock-gating registers.
- Dependencies/integration: uses Radeon VCE firmware blob (`rdev->vce_fw`), ring infrastructure, family IDs, and ring indices `TN_RING_TYPE_VCE1_INDEX`/`VCE2_INDEX`; Trinity DPM calls `vce_v1_0_enable_mgcg()`.
- Risks: firmware loading depends on an exact signed layout and supported chip-id list; resume/start use polling/timeouts with hard failure on status bits; ring initialization assumes both rings are valid and independently testable.
- Study notes: the signed-firmware packaging path is the most ABI-relevant part here; MGCG functions are the direct cross-file dependency for DPM.
