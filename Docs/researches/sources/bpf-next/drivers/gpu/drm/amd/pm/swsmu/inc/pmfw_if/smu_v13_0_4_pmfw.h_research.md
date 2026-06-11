# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_pmfw.h`
- Purpose: PMFW feature/scratch layout for SMU v13.0.4 with ISP/IPU and DVO additions.
- Important symbols/config: includes `smu13_driver_if_v13_0_4.h`; 59 feature bits including `FEATURE_IPU_DPM_BIT`, `FEATURE_DVO_BIT`, `FEATURE_DS_IPUCLK_BIT`; `FwStatus_t` similar to v13.0.1 with a full 32-bit `P2JobHandler`.
- Dependencies: explicit include of the v13.0.4 driver-if header.
- Integration role: feature bitmap and live state decoder for the matching PMFW.
- Risks: comments indicate temporary semantic substitutions (`FEATURE_DVO_BIT` replacing former `RSMU_LOW_POWER` slot). Cross-generation feature-bit names are not stable.
- Study notes: look at changed feature slots rather than the repeated scratch layout; the meaningful evolution is in the feature catalog.
