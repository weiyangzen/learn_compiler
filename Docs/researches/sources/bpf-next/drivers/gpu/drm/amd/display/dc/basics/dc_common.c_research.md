# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/dc_common.c

Source group: `group-001377-12754a7ae67f`
Grouped report: `Docs/researches/groups/group-001377-12754a7ae67f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/dc_common.c`
- Purpose: small display-core helpers for color-space classification, pipe-tree visibility, and prescale parameter generation.
- Important symbols/config: `is_rgb_cspace()` classifies `enum dc_color_space`; `is_lower_pipe_tree_visible()`, `is_upper_pipe_tree_visible()`, and `is_pipe_tree_visible()` recursively inspect `pipe_ctx`/`plane_state->visible`; `build_prescale_params()` computes three identical scale channels or falls back to `0x2000`.
- Dependencies: includes `core_types.h`, `dc_common.h`, and `basics/conversion.h`. Uses `BREAK_TO_DEBUGGER()`, `dc_fixpt_mul()`, `dc_fixpt_from_fraction()`, and `fixed_point_to_int_frac()`.
- Integration role: common utility code reused by higher display-pipeline logic. `build_prescale_params()` bridges plane-state/color-adjustment metadata into hardware-ready scale fields.
- Risks: visibility helpers assume the pipe graph is acyclic; malformed links would recurse indefinitely. `is_rgb_cspace()` defaults to debugger break on unknown enum values, so enum growth requires maintenance. `build_prescale_params()` hardcodes `0x2000` as identity and applies scaling only for a narrow set of video-format conditions.
- Study notes: the prescale path multiplies `coeff_reduction_factor` by `256/255` before S2D13 conversion, implying a hardware-specific bias/normalization correction rather than a raw coefficient pass-through.
