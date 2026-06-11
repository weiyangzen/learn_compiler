## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.h`
- Purpose: public calculation surface for the DCN4 DML2 core. It exposes mode-support, mode-programming, watermark/ARB/register extraction, support-info extraction, FAMS2 programming, DPTE row-height, cursor DLG, and enum-to-string helpers.
- Important symbols: `dml2_core_calcs_mode_support_ex`, `dml2_core_calcs_mode_programming_ex`, `dml2_core_calcs_get_*` accessors, `dml2_core_calcs_get_stream_fams2_programming`, `dml2_core_calcs_get_global_fams2_programming`.
- Dependencies: leans on `dml2_core_shared_types.h` for the large internal state types and forward-declares many register/programming structs, so this header is an API boundary rather than an implementation detail dump.
- Integration role: callers appear to run support/programming once, then read back derived register blocks and informative/support metadata from the populated `mode_lib`.
- Risks/study notes: the API is heavily in/out pointer based and index based (`pipe_index`, `plane_index`), so correctness depends on stable plane/pipe mapping. The typoed type name `display_configuation_with_meta` is visible in the API and is therefore ABI-relevant inside this subtree.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.c`
- Purpose: project-ID based constructor for `dml2_core_instance`.
- Important symbols: `dml2_core_create`, `core_dcn4_initialize`, `core_dcn4_mode_support`, `core_dcn4_mode_programming`, `core_dcn42_initialize`.
- Dependencies: pulls implementation entry points from `dml2_core_dcn4.h` and zeroes the instance with `memset`.
- Integration role: central dispatch point that binds the generic core interface to DCN4/DCN42 implementations. `dml2_project_dcn4x_stage1` is explicitly unsupported here.
- Risks/study notes: stage2/stage2_auto_drr_svp reuse the same DCN4 function table; only DCN42 swaps `initialize`. Unsupported/invalid projects silently return `false`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.h`
- Purpose: tiny declaration header for the core factory.
- Important symbols: `dml2_core_create`.
- Dependencies: includes `dml2_internal_shared_types.h` and `dml_top_types.h` for `enum dml2_project_id` and `struct dml2_core_instance`.
- Integration role: public entry for wiring a per-project core backend.
- Risks/study notes: none in the header itself; behavior is entirely in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_shared_types.h`
- Purpose: the central internal type bank for DML2 core calculations. It defines constants, internal enums, pipe/IP/SOC/programming/support structs, scratch locals, calculator parameter bundles, and the top-level `dml2_core_internal_display_mode_lib`.
- Important symbols: `dml2_core_ip_params`, `dml2_core_internal_DmlPipe`, `dml2_core_internal_mode_support_info`, `dml2_core_internal_mode_support`, `dml2_core_internal_mode_program`, `dml2_core_internal_scratch`, `dml2_core_internal_display_mode_lib`, `dml2_core_calcs_mode_support_ex`, `dml2_core_calcs_mode_programming_ex`.
- Dependencies: imports external/top-level display and type headers, then fans those through almost every internal interface. `__DML_VBA_DEBUG__` is enabled here, so debug logging is a compile-time property of this subtree.
- Integration role: effectively the shared memory contract between support calculation, programming calculation, PM/DPM mapping, and register extraction. The many `*_params` structs also document the calculator decomposition.
- Risks/study notes: this file is structurally critical and fragile. There is extensive duplication between mode-support and mode-programming fields, many plane-indexed arrays keyed by `DML2_MAX_PLANES`, and large scratch structs that likely impact stack/instance size. Study it as the schema for all later files, especially the bandwidth/watermark fields and the plane/pipe bookkeeping arrays.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.c`
- Purpose: utility/helpers for format classification, logging, pipe/plane mapping, swizzle/tile interpretation, clock-table lookup, phantom SubVP expansion, encoder/link classification, and small math helpers.
- Important symbols: `dml2_core_utils_print_mode_support_info`, `dml2_core_utils_get_stream_output_bpp`, `dml2_core_utils_pipe_plane_mapping`, `dml2_core_utils_expand_implict_subvp`, `dml2_core_utils_get_qos_param_index`, `dml2_core_utils_get_active_min_uclk_dpm_index`.
- Dependencies: relies on enums and structs from internal shared types plus `DML_ASSERT`, `DML_LOG_VERBOSE`, and float-math helpers like `math_ceil2`, `math_min2`, `math_log2_approx`.
- Integration role: glue logic used by higher-level core and PMO/DPM code to derive common facts without duplicating format/encoder/timing rules.
- Risks/study notes: `dml2_core_utils_div_rem` only reports whether there was a fractional remainder, not the numeric remainder; callers must expect that semantics. `dml2_core_utils_get_segment_horizontal_contiguous` ignores `sw_mode` and only checks `byte_per_pixel != 2`, which may be intentional but is easy to misread. Phantom SubVP expansion mutates counts and remap tables, so later code must consume the expanded config consistently.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.h`
- Purpose: declarations for the core utility layer.
- Important symbols: prototypes for the format predicates, logging helpers, clock-table helpers, phantom expansion, encoder/link helpers, and frame-time calculation.
- Dependencies: includes `dml2_internal_shared_types.h`, `dml2_debug.h`, and `lib_float_math.h`.
- Integration role: shared helper surface for core, PMO, and DPMM code.
- Risks/study notes: exposes many predicates that encode hardware policy; these are worth tracing before changing any format/link handling.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.c`
- Purpose: maps DML mode-support results into SoC/DPM minimum clocks and watermark register programming for DCN4/DCN42.
- Important symbols: `dpmm_dcn3_map_mode_to_soc_dpm`, `dpmm_dcn4_map_mode_to_soc_dpm`, `dpmm_dcn4_map_watermarks`, `dpmm_dcn42_map_watermarks`, plus internal helpers for bandwidth-to-clock conversion, DFS/non-DFS rounding, DPM-table mapping, trivial timing sync checks, and PM-feature eligibility.
- Dependencies: consumes `display_cfg->mode_support_result`, SoC QoS derate tables, clock tables, power-management parameters, and writes `dml2_display_cfg_programming`.
- Integration role: sits between core calculations and final hardware programming. It converts computed bandwidth/latency requirements into concrete UCLK/FCLK/DCFCLK/DISPCLK/DPPCLK/DTBCLK/DSCCLK values and watermark register sets.
- Risks/study notes: this file encodes a lot of policy. The comment in `round_up_and_copy_to_next_dpm` documents a fixed out-of-bounds bug for empty clock tables; that boundary is important elsewhere too. `get_displays_with_fams_mask` appears to test `plane_descriptors->overrides...` without indexing by `i`, which is suspicious because it always reads the first plane. Watermark mapping duplicates set A into B/C/D for DCN42, implying no per-set differentiation here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.h`
- Purpose: declarations for DCN4-family DPMM functions.
- Important symbols: `dpmm_dcn3_map_mode_to_soc_dpm`, `dpmm_dcn4_map_mode_to_soc_dpm`, `dpmm_dcn4_map_watermarks`, `dpmm_dcn42_map_watermarks`.
- Dependencies: `dml2_internal_shared_types.h`.
- Integration role: backend API used by the DPMM factory.
- Risks/study notes: naming is historical/mixed; DCN4 factory still routes some projects to `dpmm_dcn3_map_mode_to_soc_dpm`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_factory.c`
- Purpose: project-ID based constructor for DPMM instances.
- Important symbols: `dml2_dpmm_create`, `dummy_map_mode_to_soc_dpm`, `dummy_map_watermarks`.
- Dependencies: binds to `dml2_dpmm_dcn4.h` implementations and uses `memset`.
- Integration role: chooses between no-op stage1 behavior, DCN3-style DPM mapping for some DCN4 projects, and DCN4/DCN42-specific watermark mapping.
- Risks/study notes: stage1 intentionally returns success with dummy handlers, so upstream must know that results are placeholders. `dml2_project_dcn4x_stage2` still uses dummy watermark mapping.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_factory.h`
- Purpose: declaration header for DPMM factory creation.
- Important symbols: `dml2_dpmm_create`.
- Dependencies: `dml2_internal_shared_types.h`, `dml_top_types.h`.
- Integration role: public constructor for the DPMM layer.
- Risks/study notes: none beyond factory behavior in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn4.c`
- Purpose: builds minimum-clock tables (`dml2_mcg_min_clock_table`) for DCN4 from SoC clock tables and QoS/derate information.
- Important symbols: `mcg_dcn4_build_min_clock_table`, `build_min_clk_table_fine_grained`, `build_min_clk_table_coarse_grained`, `uclk_to_dram_bw_kbps`, `round_up_to_quantized_values`.
- Dependencies: reads `dml2_soc_bb`, especially `clk_table`, `dram_config`, downspread, and QoS derates.
- Integration role: feeds the core and DPMM layers with a normalized min-clock table that relates DRAM bandwidth states to required FCLK/DCFCLK.
- Risks/study notes: fine-grained mode synthesizes clock requirements and then prunes invalid/duplicate states; that transformation is nontrivial and worth tracing carefully. The file rejects SoCs with fewer than two DCFCLK/FCLK states. Declared `mcg_dcn4_unit_test` exists only in the header, not here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn4.h`
- Purpose: declarations for DCN4 MCG support.
- Important symbols: `mcg_dcn4_build_min_clock_table`, `mcg_dcn4_unit_test`.
- Dependencies: `dml2_internal_shared_types.h`.
- Integration role: factory-facing API for min-clock generation.
- Risks/study notes: `mcg_dcn4_unit_test` is declared but not shown in the provided implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn42.c`
- Purpose: DCN42-specific min-clock table builder using coarse-grained mapping and an explicit WCK ratio in DRAM bandwidth conversion.
- Important symbols: `mcg_dcn42_build_min_clock_table`, `uclk_to_dram_bw_kbps`, `build_min_clk_table_coarse_grained`.
- Dependencies: reads `soc_bb->clk_table.wck_ratio` in addition to the normal clock tables; includes top-level SoC parameter types.
- Integration role: substitutes for DCN4 MCG when project ID is `dml2_project_dcn42`.
- Risks/study notes: unlike DCN4, this path does not derive a fine-grained table and instead mirrors the FCLK table length, padding UCLK-derived bandwidth with the last UCLK state when FCLK has more entries. The copyright year is `2026`, which distinguishes it as newer code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn42.h`
- Purpose: declaration header for DCN42 min-clock generation.
- Important symbols: `mcg_dcn42_build_min_clock_table`.
- Dependencies: `dml2_internal_shared_types.h`.
- Integration role: factory-facing API for the DCN42 MCG backend.
- Risks/study notes: minimal header; all behavior lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_factory.c`
- Purpose: project-ID based constructor for MCG instances.
- Important symbols: `dml2_mcg_create`, `dummy_build_min_clock_table`.
- Dependencies: binds to `mcg_dcn4_build_min_clock_table` and `mcg_dcn42_build_min_clock_table`.
- Integration role: selects the proper minimum-clock generator for stage1/DCN4/DCN42.
- Risks/study notes: stage1 again uses a dummy success path, so callers must treat early-stage data carefully.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_factory.h`
- Purpose: declaration header for MCG factory creation.
- Important symbols: `dml2_mcg_create`.
- Dependencies: `dml2_internal_shared_types.h`, `dml_top_types.h`.
- Integration role: public constructor for the min-clock generator.
- Risks/study notes: no additional logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.c`
- Purpose: PMO policy/optimization backend for DCN3-style flows, covering initialization, Vmin optimization, DCC/mcache optimization, and p-state support search via reserved-vblank candidates and latency-state iteration.
- Important symbols: `pmo_dcn3_initialize`, `pmo_dcn3_init_for_vmin`, `pmo_dcn3_optimize_for_vmin`, `pmo_dcn3_optimize_dcc_mcache`, `pmo_dcn3_init_for_pstate_support`, `pmo_dcn3_test_for_pstate_support`, `pmo_dcn3_optimize_for_pstate_support`.
- Dependencies: consumes display config, mode-support results, SoC PM parameters, PMO options, and PMO scratch state. Uses timing equality checks, pipe-count limits, ODM/MPC override fields, and reserved-vblank per-plane overrides.
- Integration role: this is the policy engine that mutates display configs to search for supportable/optimized configurations before core/DPM mapping runs at a chosen latency state.
- Risks/study notes: many decisions are encoded as masks and mutable scratch arrays; tracing `stage3`/`stage4` fields is essential. `optimize_dcc_mcache` mixes plane and stream indexing in the single-stream ODM path (`stream_descriptors[i]` inside a plane loop), which deserves scrutiny. The bubble-sort comment mentions `list_b` although only `list_a` exists, so comments are not fully trustworthy.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.h`
- Purpose: declarations for the DCN3 PMO backend.
- Important symbols: initialize, DCC/mcache optimization, Vmin init/test/optimize, and p-state-support init/test/optimize functions.
- Dependencies: `dml2_internal_shared_types.h`.
- Integration role: PMO factory/backend API.
- Risks/study notes: names suggest DCN3, but the logic is used in a broader DML2/DCN4 context via policy selection elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn42.c`
- Purpose: DCN42 PMO policy specialized to VBlank-only p-state strategies for 1-4 display cases.
- Important symbols: four static `dcn42_strategy_list_*_display` arrays, `pmo_dcn42_initialize`, `pmo_dcn42_test_for_pstate_support`.
- Dependencies: uses PMO scratch/init storage shaped like DCN4 PMO (`pmo_dcn4` fields), `dml2_pmo_dcn4_fams2.h` expansion helpers, and helper functions `dcn4_get_minimum_reserved_time_us_for_planes` / `dcn4_get_vactive_pstate_margin`.
- Integration role: narrows DCN42 behavior to simple VBlank strategies while reusing the DCN4 strategy-expansion infrastructure.
- Risks/study notes: comments explicitly say DCN42 does not support FAMS features like SubVP/DRR, yet initialization still routes through the FAMS2 expansion function; this seems intentional reuse, but worth validating. Test logic rejects any non-`vblank` candidate method, so mixed strategies are not supported here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn42.h`
- Purpose: declarations for the DCN42 PMO backend.
- Important symbols: `pmo_dcn42_initialize`, `pmo_dcn42_test_for_pstate_support`.
- Dependencies: `dml2_internal_shared_types.h`, plus forward declarations for the in/out structs.
- Integration role: public backend API for the DCN42 PMO policy.
- Risks/study notes: intentionally exposes only initialization and test hooks in the provided subset; any optimize path is outside this prompt.
