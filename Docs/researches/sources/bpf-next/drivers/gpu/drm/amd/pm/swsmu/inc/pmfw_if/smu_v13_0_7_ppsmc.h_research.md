# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_7_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_7_ppsmc.h`
- Purpose: SMU v13.0.7 dGPU-style PPSMC command table.
- Important symbols/config: very close to v13.0.0, including feature-mask control, BACO/D3, DPM min/max, DRAM log, GFXOFF, AC/DC/BTC, STB logging, GFX DCS, UMSCH, VFFLR, bad-page retirement, priority delta gain, IH host interrupt, and `EnableUCLKShadow`.
- Dependencies: mailbox constants only.
- Integration role: incremental message-map update for a close v13 family member.
- Risks: it omits some IDs present in v13.0.0 (`GetDebugData`, `DALNotPresent`, `Mode2Reset`) while keeping the overall structure. That makes “same as v13.0.0 plus minor tweaks” an unsafe assumption.
- Study notes: good file for spotting message stability across close ASIC revisions; most core control IDs remain unchanged.
