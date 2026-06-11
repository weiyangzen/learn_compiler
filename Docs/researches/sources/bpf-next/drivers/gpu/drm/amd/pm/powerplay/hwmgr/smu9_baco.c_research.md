# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.c

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.c`
- Purpose: minimal BACO support/state query helpers for SMU9/SOC15 hardware.
- Important symbols/config: `smu9_get_bamaco_support()` checks `PHM_PlatformCaps_BACO`, probes raw MMIO addresses `0x12074/0x12075`, then inspects `mmRCC_BIF_STRAP0` for `STRAP_PX_CAPABLE`; `smu9_baco_get_state()` reads `mmBACO_CNTL`.
- Dependencies/integration: depends on SOC15/NBIF register definitions and returns `BACO_SUPPORT` / `enum BACO_STATE` for higher-level power code.
- Risks/study notes: the function name `get_bamaco_support` looks like a typo; the raw probe addresses are undocumented in this file, so they deserve careful cross-checking against hardware docs before refactoring.
