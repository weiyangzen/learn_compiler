# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_ppsmc.h`
- Purpose: SMU v13.0.4 PPSMC interface with expanded ISP/UMSCH controls.
- Important symbols/config: documented command IDs; adds `EnableGfxImu`, ISP tile power/clock messages, UMSCH power control, and MMHUB stutter toggles. `ZStates_e` encodes allowed Z8/Z9 levels.
- Dependencies: mailbox-only header.
- Integration role: runtime control ABI for multimedia-heavy APU paths where ISP and UMSCH are first-class PM objects.
- Risks: several “reserved” or “spare” slots remain ABI-stable holes. The header uses two prefixes, `PPSMC_MSG_*` and `PPSMC_Message_*`, for adjacent commands, which is easy to mishandle in grep-based tooling.
- Study notes: use the Doxygen comments; they capture meaning better than raw names. The introduction of `ZStates_e` is notable for explicit policy arguments.
