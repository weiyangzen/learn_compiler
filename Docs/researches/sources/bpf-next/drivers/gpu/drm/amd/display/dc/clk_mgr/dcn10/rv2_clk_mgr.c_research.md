# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv2_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv2_clk_mgr.c`
RV2 variant that reuses all RV1 policy via `rv1_clk_mgr_construct()` but overrides the internal clock-setting hooks. `rv2_clk_internal_funcs` swaps in `dce112_set_dispclk` and `dce112_set_dprefclk`, so the integration difference is transport/programming path, not policy; risk is inherited RV1 behavior being assumed valid for RV2 except for those function pointers.
