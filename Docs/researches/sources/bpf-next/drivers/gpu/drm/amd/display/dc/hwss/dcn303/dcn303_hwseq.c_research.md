# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.c`
- Purpose: implements DCN3.03 no-op power-gating hooks because this generation removes the relevant PG registers.
- Important symbols: `dcn303_dpp_pg_control`, `dcn303_hubp_pg_control`, `dcn303_dsc_pg_control`, and `dcn303_enable_power_gating_plane` all explicitly ignore arguments.
- Dependencies/integration: only depends on hwseq types; all logic is deliberate no-op behavior.
- Risks/study notes: important semantic difference from DCN3.02/3.1: callers still invoke PG hooks, but hardware register programming is intentionally absent. This protects shared code from needing per-generation conditionals everywhere.
