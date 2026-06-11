# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.c

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.c`
- Purpose: constructs the DCN3.5.1 function tables by reusing most DCN3.5 behavior but swapping in 3.5.1-specific power-gating order logic.
- Important symbols/configuration: `dcn351_funcs` mainly mirrors `dcn35_funcs` but uses `dcn351_calc_blocks_to_gate/ungate` and `dcn351_hw_block_power_up/down`; private funcs mostly mirror DCN3.5.
- Dependencies/integration: continues to rely on many DCN3.2/DCN3.5 helpers, e.g. `dcn32_unblank_stream`, `dcn32_set_*_transfer_func`, `dcn35_prepare_bandwidth`, and `dcn35_root_clock_control`.
- Risks/study notes: unlike `dcn35_init.c`, this table uses `disable_link_output = dcn32_disable_link_output` and omits the `resync_fifo_dccg_dio` private hook, so 3.5.1 is not a pure superset of 3.5; those differences are worth validating against intended ASIC behavior.
