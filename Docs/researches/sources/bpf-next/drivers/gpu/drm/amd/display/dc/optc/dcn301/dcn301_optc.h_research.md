# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn301/dcn301_optc.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn301/dcn301_optc.h`
- Purpose: small DCN3.01 OPTC interface header exposing the new init and DRR/manual-trigger helpers.
- Important symbols: `dcn301_timing_generator_init`, `optc301_setup_manual_trigger`, `optc301_set_drr`.
- Dependencies: includes both `dcn20/dcn20_optc.h` and `dcn30/dcn30_optc.h`, reflecting that it composes behavior from both layers.
- Integration role: declares only the delta from DCN3.0 rather than redefining register schemas.
- Risks: because it relies on inherited schemas, generation-specific differences are easy to miss unless the caller also inspects `dcn301_optc.c`.
- Study notes: the minimal header footprint matches the minimal code delta; this is mostly a policy variant, not a new hardware model.
