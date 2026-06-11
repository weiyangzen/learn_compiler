# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_init.c`
- Purpose: customizes the DCN3.0 hwseq for DCN3.03 by swapping in no-op PG handlers.
- Important symbols: `dcn303_hw_sequencer_construct()` delegates to `dcn30_hw_sequencer_construct()` and overrides `dpp_pg_control`, `hubp_pg_control`, `dsc_pg_control`, and `enable_power_gating_plane`.
- Dependencies/integration: tight reuse of DCN3.0 base behavior with only PG differences.
- Risks/study notes: a good contrast with `dcn302_init.c`; same extension mechanism, opposite hardware capability assumption.
