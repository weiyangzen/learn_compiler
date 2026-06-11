# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v12_0_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v12_0_ppsmc.h`
- Purpose: PPSMC definitions for SMU v12.0.
- Important symbols/config: commands span GFX/ISP/VCN/SDMA power control, custom policy, power-limit query, overdrive by freq/VID, MMHUB/ATHUB gating, GPU state changes, JPEG soft min, and clock min/max requests. `eGpuChangeState_*` enum provides argument values.
- Dependencies: mailbox constants only.
- Integration role: transition-era interface with both display/media knobs and explicit force-power-down/driver-reset paths.
- Risks: several comments mark commands “Moved to VBIOS” or “Not supported”; host code must not assume declared commands are valid on the runtime firmware path.
- Study notes: the comments are important evidence of responsibility shifts from driver PMFW interface to VBIOS.
