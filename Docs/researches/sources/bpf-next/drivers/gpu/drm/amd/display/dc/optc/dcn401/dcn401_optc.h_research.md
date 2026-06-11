# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn401/dcn401_optc.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn401/dcn401_optc.h`
- Purpose: register and mask description header for DCN4.01 OPTC plus exported helper declarations.
- Important symbols: `OPTC_COMMON_MASK_SH_LIST_DCN401(mask_sh)`, `optc401_set_drr()`, `optc401_set_vtotal_min_max()`, `optc401_program_global_sync()`, `optc401_set_odm_combine()`, `optc401_wait_update_lock_status()`, `optc401_set_vupdate_keepout()`.
- Dependencies: anchored on `dcn10/dcn10_optc.h`; macro list adds newer fields like `OPTC_SEGMENT_WIDTH_LAST` and `OTG_PSTATE_*`.
- Integration role: exposes the hardware-description side of the DCN4.01 `.c` implementation and makes the newer sync/keepout fields available to `REG_*` accessors.
- Risks/study notes: unlike earlier headers, this one carries more custom API surface because later generations reuse these helpers directly; field coverage for `OTG_CURRENT_MASTER_EN_STATE` is absent here even though related waits exist in the `.c` file via inherited helpers.
