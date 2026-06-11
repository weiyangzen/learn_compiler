# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_gamma.c

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_gamma.c`
Purpose: core LUT/distributed-point generation for regamma, degamma, PQ, HLG, and FreeSync HDR tone-mapping curves.

Important symbols/configuration: global `coordinates_x[MAX_HW_POINTS + 2]`; hardcoded PQ lookup numerators for 80-nit SDR white; X-point setup (`setup_x_points_distribution`); PQ/HLG compute helpers; precompute caches (`precompute_pq`, `precompute_de_pq`); coefficient builder for sRGB/709/gamma 2.2/2.4/2.6; distributed-point builders (`build_regamma`, `build_degamma`, `build_pq`, `build_de_pq`, `build_hlg_*`, `build_freesync_hdr`); user-ramp mapping/interpolation (`find_software_points`, `calculate_interpolated_hardware_curve`, `apply_lut_1d`); public entry points `mod_color_calculate_regamma_params` and `mod_color_calculate_degamma_params`.

Dependencies/integration: depends on `dc.h`, `opp.h`, `color_gamma.h`, `color_table.h`, and fixed-point math APIs. It fills `dc_transfer_func_distributed_points` for hardware programming and optionally composes user ramps or 1D LUTs.

Risks: global mutable caches/tables and init flags are unsynchronized; many numeric branches rely on hardcoded assumptions (`sdr_white_level == 80`, fixed X-point distribution, skipped low-PQ regions, end-exponent conventions); several paths clamp silently; functions assume external structs/macros (`kvzalloc_obj`, `BREAK_TO_DEBUGGER`, `ARRAY_SIZE`) behave correctly. `apply_lut_1d` assumes 4096-entry LUT semantics. The math is dense and sensitive to fixed-point precision/domain issues.

Study notes: this is the main color-curve engine in the subset. Read alongside `fixed31_32.h` and `color_table.c`. The public flow is: generate base curve by transfer function, optionally map through user ramp/custom LUT, then emit distributed points for hardware.
