# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_init.c`
- Purpose: adapts the DCN3.0 hwseq to DCN3.02 by overriding only power-gating hooks.
- Important symbols: `dcn302_hw_sequencer_construct()` first calls `dcn30_hw_sequencer_construct(dc)` and then rewrites `dc->hwseq->funcs.{dpp_pg_control,hubp_pg_control,dsc_pg_control}`.
- Dependencies/integration: depends on DCN3.0 base constructor and DCN3.02 register-level PG handlers.
- Risks/study notes: extremely focused override model; useful as a template for later minor-generation deltas.
