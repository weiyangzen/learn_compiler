# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_init.c

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_init.c`
- Purpose: constructs the DCN3.5 function tables, selecting new DCN3.5 behaviors where hardware topology/power sequencing differs from DCN3.2.
- Important symbols/configuration: `dcn35_funcs` switches to `dcn35_init_hw`, `dcn35_prepare_bandwidth`, `dcn35_optimize_bandwidth`, `dcn35_disable_plane`, cursor offload hooks, block-gating calculators, and `hardware_release`; private funcs add `dcn35_init_pipes`, root-clock controls, `enable_plane`, and DP divider policy.
- Dependencies/integration: still reuses `dcn32_set_input_transfer_func`, `dcn32_set_output_transfer_func`, `dcn32_calculate_dccg_k1_k2_values`, and `dcn32_dsc_pg_status`, showing DCN3.5 is evolutionary rather than a clean rewrite.
- Risks/study notes: differences from `dcn351_init.c` are subtle but meaningful, especially `disable_link_output = dcn35_disable_link_output` and `resync_fifo_dccg_dio = dcn314_resync_fifo_dccg_dio`; generation mix-ups here would change low-level bring-up behavior.
