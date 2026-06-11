# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_init.c`
- Purpose: installs the DCN3.14 hwseq tables by combining DCN3.1 init/reset behavior with DCN3.14-specific ODM, divider, PG, and link-disable hooks.
- Important symbols: public vtable overrides `disable_link_output` and `calculate_pix_rate_divider`; private vtable overrides `enable_power_gating_plane`, `dpp_root_clock_control`, `dpp_pg_control`, `update_odm`, `dsc_pg_control`, `calculate_dccg_k1_k2_values`, and `resync_fifo_dccg_dio`.
- Dependencies/integration: heavily reuses DCN3.0/DCN3.1 common behavior while selectively replacing hardware-sensitive pieces.
- Risks/study notes: this file shows the intended extension style for new ASICs: keep high-level flow, swap only the hooks affected by hardware topology or clocking differences.
