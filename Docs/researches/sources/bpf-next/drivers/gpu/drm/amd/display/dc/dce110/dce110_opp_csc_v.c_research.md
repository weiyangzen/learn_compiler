# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_csc_v.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_csc_v.c`
- Purpose: programs underlay/output-pipe color-space conversion, including input CSC, output CSC, graphics CSC mode selection, and denormalization setup.
- Important symbols: `global_color_matrix`, `input_csc_matrix`, `program_color_matrix_v`, `configure_graphics_mode_v`, `program_input_csc`, `set_Denormalization`, `dce110_opp_v_set_csc_default`, `dce110_opp_v_set_csc_adjustment`.
- Dependencies: DCE11 CSC register headers, `dce110_transform_v.h`, DAL color-space/depth enums, `out_csc_color_matrix`, `default_adjustment`.
- Integration role: exported callbacks are wired into `transform_funcs` in `dce110_transform_v.c`; this is the CSC programming layer for the underlay transform/OPP path.
- Risks: limited color-space support paths return `false`; several comments note incomplete correctness (`TODO: correct values below`, denorm depth note, underlay 10+ bit limitation); matrix bank switching relies on alternating set A/B logic.
- Study notes: output CSC uses fixed-point register encodings (mostly S2.13/S0.13); input CSC forces `INPUT_CSC_INPUT_TYPE=2` based on an 8-bit-only underlay assumption.
