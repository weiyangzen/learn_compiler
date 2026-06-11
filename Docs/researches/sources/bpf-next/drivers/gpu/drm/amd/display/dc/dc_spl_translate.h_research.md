# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_spl_translate.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_spl_translate.h`
- Purpose: exported translator declarations for SPL/DC interoperability.
- Important symbols/config: `translate_SPL_in_params_from_pipe_ctx` and `translate_SPL_out_params_to_pipe_ctx`.
- Dependencies/integration/risk: includes `dc.h`, `resource.h`, `dm_helpers.h`; integration role is explicit adapter glue rather than business logic. Study note: callers need `pipe_ctx`, so this sits after resource assignment, not before validation.
