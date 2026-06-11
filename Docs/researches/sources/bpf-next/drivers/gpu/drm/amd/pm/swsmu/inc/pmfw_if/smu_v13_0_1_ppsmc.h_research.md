# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_ppsmc.h`
- Purpose: documented PPSMC command set for SMU v13.0.1/Yellow Carp.
- Important symbols/config: Doxygen-style comments for each command; commands cover GFXOFF, VCN/JPEG, GFX force power down, driver table transfer, mode-2 reset, SOC/FCLK/VCN min/max, Z-states allow/disallow, and active WGP request/query. `Mode_Reset_e` enumerates reset arguments.
- Dependencies: mailbox-only header.
- Integration role: readable host control contract; more documentation-heavy than most peer headers.
- Risks: comments mark `ActiveProcessNotify` deprecated and define only a compact command set, so reusing later-generation assumptions will fail. `PPSMC_MSG_SPARE` occupies `0x16`.
- Study notes: this is the easiest PPSMC header to read because nearly every command is described inline; useful as a semantic anchor for less-documented variants.
