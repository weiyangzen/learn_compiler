# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_init.c`
- Purpose: installs the DCN3.1 hwseq function tables.
- Important symbols: public vtable swaps in `dcn31_init_hw`, `dcn31_update_info_frame`, `dcn31_init_sys_ctx`, Z10 hooks, static-screen control, HPO setup, and underflow debug. Private vtable swaps in `dcn31_reset_hw_ctx_wrap`, `dcn31_enable_power_gating_plane`, `dcn31_hubp_pg_control`, `dcn31_dsc_pg_control`, and HPO setup.
- Dependencies/integration: reuses a wide base of DCN2.0/DCN2.1/DCN3.0 helpers while inserting DCN3.1-only reset/power behavior.
- Risks/study notes: note the split where public `set_backlight_level` still points to `dcn21_set_backlight_level`, not `dcn31_set_backlight_level`; the latter exists in the hwseq file but is not selected here in the visible table.
