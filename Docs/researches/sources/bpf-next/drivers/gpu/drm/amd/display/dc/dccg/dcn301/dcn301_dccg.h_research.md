# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.h`
- Purpose: DCN3.01-specific register-list/mask definition header.
- Important symbols/config: `DCCG_REG_LIST_DCN301` exposes only four `DPPCLK_DTO_PARAM` instances plus shared control regs; `DCCG_MASK_SH_LIST_DCN301` maps just the needed DTO/refclk fields; declares `dccg301_create`.
- Dependencies/integration/risk: includes `dcn20/dcn20_dccg.h`; it represents a reduced-resource ASIC variant. Study note: compared with `dcn30_dccg.h`, this header makes the hardware downsizing explicit.
