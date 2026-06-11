# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce100/dce100_hwseq.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce100/dce100_hwseq.c`
Purpose: DCE10-specific hardware sequencer extensions around display power gating and bandwidth preparation/optimization, plus a helper to clear DCC/tiling through the memory-input block.

Important symbols/configuration: `reg_offsets` and `HW_REG_CRTC` compute per-CRTC register addresses; `dce100_enable_display_power_gating` invokes BIOS `enable_disp_power_gating`, maps `pipe_gating_control` to ASIC actions, and resets `MASTER_UPDATE_MODE` to 0 after the BIOS call; `dce100_prepare_bandwidth` and `dce100_optimize_bandwidth` both call `dce110_set_safe_displaymarks` then update clocks with different optimization flags; `dce100_hw_sequencer_construct` layers DCE100 overrides onto the DCE110 sequencer; `dce100_reset_surface_dcc_and_tiling` uses the per-pipe `mem_input` to clear tiling and force an immediate flip.

Dependencies/integration: Depends on BIOS callbacks, clock manager callbacks, DCE110 helper code, and the per-pipe `mem_input` abstraction. It plugs generation-specific policy into the shared `dc->hwseq`/`dc->hwss` function tables.

Risks/study notes: The power-gating helper relies on BIOS side effects and then compensates for them by rewriting `MASTER_UPDATE_MODE`; that coupling is fragile. The surface reset helper assumes `mem_input_program_surface_flip_and_addr` is the correct way to make the tiling/DCC change visible immediately.
