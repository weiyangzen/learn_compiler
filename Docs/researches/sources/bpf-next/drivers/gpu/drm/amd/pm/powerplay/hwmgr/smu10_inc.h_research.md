# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`
- Purpose: small include aggregator for SMU10-specific register definition headers.
- Important symbols: imports MP, NBIO, and THM default/offset/sh_mask headers; defines `ixDDI_PHY_GEN_STATUS`.
- Dependencies: generated ASIC register headers under `asic_reg/...`.
- Integration role: centralizes low-level register constants used by SMU10 backend code.
- Study notes: no logic here; its value is ABI/register naming consistency.
