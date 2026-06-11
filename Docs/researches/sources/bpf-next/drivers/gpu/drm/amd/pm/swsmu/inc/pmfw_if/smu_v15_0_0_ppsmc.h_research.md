# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_ppsmc.h`
- Purpose: documented PPSMC command map for SMU15.0.0.
- Important symbols/config: compact APU-style command set with VCN/JPEG/UMSCH/VPE/LSDMA control, GFX soft min/max, FCLK/SOCCLK/VCN/VPE soft mins/maxes, GFXOFF allow/disallow, SmartShift status query, unload prep, and table transfers. Includes `Mode_Reset_e` and `ZStates_e`.
- Dependencies: mailbox constants only.
- Integration role: primary host control plane for SMU15 PMFW.
- Risks: unlike older headers, there are no explicit driver-dram-address commands here; table transfer likely depends on state established elsewhere. Consumers ported from v14 will need to account for that reduced surface. The interface is strongly generation-specific despite familiar command names.
- Study notes: this header shows a deliberate narrowing/simplification versus v14.0.0 PPSMC while keeping the same documented style.
