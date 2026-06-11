# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.h

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.h`
- Purpose: Renoir header exposing the policy registration function and fixed UMD pstate constants.
- Important symbols: `renoir_set_ppt_funcs`, `RENOIR_UMD_PSTATE_GFXCLK`, `RENOIR_UMD_PSTATE_SOCCLK`, `RENOIR_UMD_PSTATE_FCLK`, `RENOIR_UMD_PSTATE_VCNCLK`.
- Configuration role: constants are consumed by Renoir performance-level and clock-level emission code as fixed policy targets.
- Dependencies: only the existence of `struct smu_context` from surrounding includes.
- Integration role: tiny API/config header paired with `renoir_ppt.c`.
- Risks: `RENOIR_UMD_PSTATE_VCNCLK` is a packed hex literal rather than plain MHz, which matters when reading `SetHardMinVcn`/`SetSoftMaxVcn` call sites.
- Study notes: keep this open when reading Renoir profile code; it explains why some clock settings are hardcoded instead of table-derived.
