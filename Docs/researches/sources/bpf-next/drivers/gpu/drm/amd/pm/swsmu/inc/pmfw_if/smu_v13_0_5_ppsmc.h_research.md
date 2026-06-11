# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_ppsmc.h`
- Purpose: compact PPSMC map for SMU v13.0.5.
- Important symbols/config: only 27 commands: GFXOFF enable/disable/allow/disallow, VCN/JPEG power, table transfer, driver reset, soft min/max GFX/VCN, feature query, driver-if version, and unload prep.
- Dependencies: mailbox constants only.
- Integration role: stripped-down host control plane compared with v13.0.4/v13.0.12, likely for a device with less exposed PMFW functionality.
- Risks: command numbering starts at decimal literals without hex formatting, but values are the same kind of ABI constants. Sparse functionality means generic PMFW control code must gate features per generation.
- Study notes: the small surface area is the headline; compare it against v13.0.4 to see how much generation-specific pruning happened.
