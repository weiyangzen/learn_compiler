# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c`
- Purpose: implements DCE11.2 frame-buffer compression (FBC) and low-power tiling (LPT) control, including capability setup, enable/disable, compressed-surface programming, and invalidation triggers.
- Important symbols: `reg_offsets`, `lpt_size_alignment`, `lpt_memory_control_config`, `dce112_compressor_power_up_fbc`, `dce112_compressor_enable_fbc`, `dce112_compressor_disable_fbc`, `dce112_compressor_program_lpt_control`, `dce112_compressor_set_fbc_invalidation_triggers`, `dce112_compressor_construct/create/destroy`.
- Dependencies: DCE11.2 and GMC 8.1 register headers, BIOS panel-info query, logger interface, `compressor` base types from `dce112_compressor.h`.
- Integration role: backend object for compressed framebuffer support, keyed to display pipe instance through per-pipe register offsets.
- Risks: heavy dependence on hardware options/state initialized elsewhere (`memory_bus_width`, bank/channel geometry); enable logic has hard-coded constraints (`paths_num < 2`, one-channel LPT, resolution threshold); several warnings rather than hard failures on invalid config.
- Study notes: FBC enable toggles `FBC_GRPH_COMP_EN` off/on again as a hardware workaround; compressed pitch is derived from 256-pixel chunk alignment and assumes 1:1 compression bookkeeping.
