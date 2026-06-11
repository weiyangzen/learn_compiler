# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.c

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.c`
- Purpose: very thin DCE8 specialization layer that reuses DCE11 sequencing and swaps a few helper hooks back to DCE100-era implementations.
- Important symbols/config:
  - `dce80_hw_sequencer_construct()` is the only function.
  - Overrides:
    - `enable_display_power_gating = dce100_enable_display_power_gating`
    - `pipe_control_lock = dce_pipe_control_lock`
    - `prepare_bandwidth = dce100_prepare_bandwidth`
    - `optimize_bandwidth = dce100_optimize_bandwidth`
    - `clear_surface_dcc_and_tiling = dce100_reset_surface_dcc_and_tiling`
- Dependencies/integration:
  - Depends directly on DCE11 constructor plus DCE100 helper functions and DCE8 register headers.
  - This file’s role is mostly vtable composition rather than new logic.
- Risks:
  - No DCE8-specific behavioral comments beyond constructor composition, so correctness rests on inherited DCE11 behavior being sufficiently compatible.
- Study notes:
  - This is the simplest variant in the set; use it as a reference for the “inherit and patch hooks” pattern.
