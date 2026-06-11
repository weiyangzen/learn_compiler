# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.c

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.c`
- Purpose: assembles the DCN3.2 function tables by mixing reused DCE/DCN1x/DCN2x/DCN3x routines with DCN3.2-specific hooks.
- Important symbols/configuration: `dcn32_funcs` is the user-facing `hw_sequencer_funcs` table; `dcn32_private_funcs` is the lower-level `hwseq_private_funcs`; DCN3.2 overrides are concentrated around idle power, SubVP/phantom, MALL, DSC, ODM, pixel-rate calculation, and HW init.
- Dependencies/integration: explicitly shows inheritance strategy across generations, e.g. `dce110_apply_ctx_to_hw`, `dcn20_program_front_end_for_ctx`, `dcn31_set_static_screen_control`, and DCN3.2-specific entries such as `dcn32_update_dsc_pg`.
- Risks/study notes: function-table composition is the architectural center of this codepath; study this file first when tracing behavior because a “DCN32 bug” may actually resolve into reused older-gen logic.
