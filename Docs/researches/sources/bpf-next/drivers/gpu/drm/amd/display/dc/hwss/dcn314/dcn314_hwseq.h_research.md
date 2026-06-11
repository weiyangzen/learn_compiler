# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.h

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.h`
- Purpose: declares DCN3.14-specific ODM, PG, divider, resync, and link-disable helpers.
- Important symbols: exported functions include `dcn314_update_odm`, `dcn314_dsc_pg_control`, `dcn314_enable_power_gating_plane`, `dcn314_calculate_dccg_k1_k2_values`, `dcn314_calculate_pix_rate_divider`, `dcn314_resync_fifo_dccg_dio`, `dcn314_dpp_root_clock_control`, `dcn314_disable_link_output`, and `dcn314_dpp_pg_control`.
- Dependencies/integration: consumed by `dcn314_init.c`.
- Risks/study notes: header makes clear DCN3.14’s main deltas are ODM/clocking/link sequencing, not a wholesale hwseq rewrite.
