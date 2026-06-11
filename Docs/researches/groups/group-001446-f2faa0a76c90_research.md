## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- Purpose: DCN4.2 display resource bring-up file. It defines register address tables, per-block constructors/destructors, ASIC capability defaults, bandwidth hooks, and the main `dcn42_resource_construct()` / `dcn42_create_resource_pool()` path.
- Important symbols: register-init macros (`SR`, `SRI`, `SRII`, `NBIO_SR`, etc.), capability/default structs (`res_cap_dcn42`, `plane_cap`, `debug_defaults_drv`, `config_defaults`), block creators such as `dcn42_hubbub_create`, `dcn42_hubp_create`, `dcn42_dpp_create`, `dcn42_link_encoder_create`, and dispatch tables `res_create_funcs` / `dcn42_res_pool_funcs`.
- Dependencies: extensive reuse of prior DCN generations for constructors and helpers (`dcn20/30/31/32/35/401`), DMUB feature blocks (`abm`, `psr`, `replay`), IRQ service, DML2 (`dml2_validate`, `dml2_reinit`, `dml2_prepare_mcache_programming`), link encoder assignment helpers, VM helper, and clock manager data.
- Integration role: this is the ASIC-specific glue between generic DC resource management and the concrete DCN4.2 hardware blocks. It fills `dc->caps`, `dc->config`, resource arrays, DML2 options, and per-pipe/per-link objects used by the rest of the display stack.
- Risks: heavy macro-expanded register lists are easy to drift from hardware headers; `dcn42_get_preferred_eng_id_dpia()` has no bounds check; `dcn42_link_enc_create_minimal()` relies on globally initialized `link_enc_regs`; IRQ destruction is performed inside the per-pipe loop; `dcn42_create_resource_pool()` allocates `sizeof(struct dcn401_resource_pool)` while returning a `dcn42_resource_pool`, which is worth auditing even if layouts currently match.
- Study notes: pipe fuse handling compresses physical pipe instances into dense pool slots via `j`, so pool index and HW instance can differ; `dcn42_build_pipe_pix_clk_params()` contains the TMDS/DP-specific pixel-per-cycle policy; bandwidth validation is delegated to DML2, with z-state policy added only in programming mode.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.h`
- Purpose: DCN4.2 resource header exposing the pool type, constructor API, FPU-facing bandwidth API, and most importantly the register-list macros consumed by `dcn42_resource.c`.
- Important symbols: `TO_DCN42_RES_POOL`, large register list macros such as `DPP_REG_LIST_DCN42_COMMON_RI`, `SE_DCN42_REG_LIST_RI`, `DCN42_HPO_DP_STREAM_ENC_REG_LIST_RI`, `DCCG_REG_LIST_DCN42_RI`, `OPTC_COMMON_REG_LIST_DCN42_RI`, `CS_COMMON_REG_LIST_DCN42_RI`, `ABM_DCN42_REG_LIST_RI`, `HUBP_REG_LIST_DCN42_RI`, and declarations for `dcn42_create_resource_pool`, `dcn42_validate_bandwidth`, `dcn42_prepare_mcache_programming`.
- Dependencies: assumes the including translation unit provides the generic register helper macros (`SR`, `SRI`, `SRI_ARR`, etc.) and register offset symbols from hardware headers; includes only `core_types.h` directly.
- Integration role: acts more like a register-schema file than a normal header. The macros materialize per-block register structs used during construction of DPP, stream encoder, DCCG, OPTC, ABM, clock source, and HUBP objects.
- Risks: the macros are long and duplicated in places, so accidental duplicate register entries or stale mappings are hard to spot; they are not standalone and are tightly coupled to inclusion order and macro environment.
- Study notes: useful to read alongside `dcn42_resource.c`; most ASIC “shape” is expressed here as register coverage rather than logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.c`
- Purpose: floating-point sideband logic for DCN4.2 resource code, currently limited to z-state support policy.
- Important symbols: `dcn42_decide_zstate_support()`.
- Dependencies: `dc`, `dc_state`, per-pipe `plane_state`, eDP/PSR/replay state on `dc_link`, and DML-produced bandwidth results in `context->bw_ctx.bw.dcn.clk`.
- Integration role: invoked from `dcn42_validate_bandwidth()` after DML2 validation when the caller requested programming-aware validation.
- Risks: logic explicitly handles only empty contexts and single-stream eDP specially; everything else falls back to `DCN_ZSTATE_SUPPORT_DISALLOW`. It assumes the single eDP stream has valid `sink`/`link` paths.
- Study notes: DCN4.2 explicitly disallows Z10 here; the only allowed low-power outcome is “Z8 only”.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.h`
- Purpose: declaration header for the FPU-only z-state helper.
- Important symbols: `dcn42_decide_zstate_support(struct dc *dc, struct dc_state *context)`.
- Dependencies: `core_types.h` for `struct dc` / `struct dc_state`.
- Integration role: keeps the FP-enabled logic split from the main resource file, matching the kernel’s FPU/non-FPU compilation pattern.
- Risks: none in the header itself beyond the usual need to keep declaration and FP build rules aligned.
- Study notes: this file is intentionally minimal; the interesting behavior is entirely in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/Makefile`
- Purpose: build wiring for the `soc_and_ip_translator` component.
- Important configuration: `soc_and_ip_translator_ccflags := $(CC_FLAGS_FPU)` and matching `CFLAGS_REMOVE_* := $(CC_FLAGS_NO_FPU)` for `dcn401_soc_and_ip_translator.o` and `dcn42_soc_and_ip_translator.o`.
- Dependencies: kernel AMD display build variables such as `AMDDALPATH`, `AMD_DISPLAY_FILES`, `CC_FLAGS_FPU`, and `CC_FLAGS_NO_FPU`.
- Integration role: ensures the DCN401/DCN42 translator objects are compiled with FPU enabled because they manipulate bounding-box data and floating-point-heavy DML structures.
- Risks: only the version-specific objects are tagged FPU; adding a new translator requires updating this file or it will silently compile with the wrong flags.
- Study notes: the generic `soc_and_ip_translator.o` itself is not marked FPU, which matches its factory-only role.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.c`
- Purpose: builds a runtime-correct DML2 SoC bounding box and IP capability view for DCN4.01 from static defaults plus live firmware/software data.
- Important symbols: `get_default_soc_bb`, `dcn401_convert_dc_clock_table_to_soc_bb_clock_table`, `dcn401_update_soc_bb_with_values_from_clk_mgr`, `dcn401_update_soc_bb_with_values_from_vbios`, `dcn401_update_soc_bb_with_values_from_software_policy`, `dcn401_get_soc_bb`, `dcn401_construct_soc_and_ip_translator`.
- Dependencies: static bounding-box data from `bounding_boxes/dcn4_soc_bb.h`, SMU/clock manager bandwidth tables, VBIOS bounding-box fields, software overrides in `dc->bb_overrides`, and DML2 structures/types.
- Integration role: supplies translator callbacks used by the generic `soc_and_ip_translator` factory so DML2 sees hardware-version-specific limits in a uniform form.
- Risks: repetitive per-clock translation logic is error-prone to maintain; `use_clock_dc_limits` can truncate tables mid-stream; `wck_ratio` population is conditional on `ENABLE_WCK`, so build configuration changes structure contents.
- Study notes: precedence is explicit and important: static defaults first, then clk_mgr, then VBIOS, then software policy overrides.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.h`
- Purpose: public interface for the DCN4.01 translator and reusable helper routines.
- Important symbols: `dcn401_construct_soc_and_ip_translator`, `dcn401_get_soc_bb`, and the three update helpers for clk_mgr, VBIOS, and software policy.
- Dependencies: `core_types.h`, `dc.h`, `clk_mgr.h`, `soc_and_ip_translator.h`, and DML2 SoC parameter types.
- Integration role: exposes DCN401 behavior both to the generic factory and to higher revisions that reuse parts of the implementation.
- Risks: exporting the helper functions creates intentional cross-version coupling; later revisions can inherit DCN401 policy accidentally if reuse is not carefully audited.
- Study notes: DCN42 visibly reuses the VBIOS/software-policy helper layer from this header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn42/dcn42_soc_and_ip_translator.c`
- Purpose: DCN4.2-specific translator for DML2 SoC bounding boxes and IP caps, with revised clock-table handling relative to DCN4.01.
- Important symbols: `get_default_soc_bb`, `dcn42_convert_dc_clock_table_to_soc_bb_clock_table`, `dcn42_update_soc_bb_with_values_from_clk_mgr`, `dcn42_get_soc_bb`, `dcn42_construct_soc_and_ip_translator`.
- Dependencies: `bounding_boxes/dcn42_soc_bb.h`, DCN401 helper functions for VBIOS/software-policy overlay, clock manager bandwidth tables, and DDR5-specific power management constants.
- Integration role: selected for `DCN_VERSION_4_2`; converts PMFW/SMU runtime clock information into the DML2 bounding-box model expected by bandwidth validation.
- Risks: `dc->clk_mgr->bw_params->vram_type` is dereferenced without a local null check after only checking SMU presence; fclk is reconstructed to satisfy a `>= 2x DCFCLK` heuristic rather than directly mirroring firmware levels; dispclk/dppclk are intentionally collapsed to fine-grain endpoints, which loses intermediate levels.
- Study notes: unlike DCN401, this code treats dispclk/dppclk as always fine-grain and also updates `soc_bb->vmin_limit.dispclk_khz`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn42/dcn42_soc_and_ip_translator.h`
- Purpose: declaration header for the DCN4.2 translator.
- Important symbols: `dcn42_construct_soc_and_ip_translator`, `dcn42_get_soc_bb`.
- Dependencies: `core_types.h`, `dc.h`, `clk_mgr.h`, `dml_top_soc_parameter_types.h`, `soc_and_ip_translator.h`.
- Integration role: lets the generic factory construct the DCN4.2 translator and call into its SoC bounding-box implementation.
- Risks: include path differs from the DCN401 header (`dml_top_soc_parameter_types.h` vs `dml2_0/dml21/inc/...`), so include-tree consistency is worth checking in the broader tree.
- Study notes: small API surface; most policy lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/soc_and_ip_translator.c`
- Purpose: version-dispatch factory and destructor for the translator abstraction.
- Important symbols: `dc_construct_soc_and_ip_translator`, `dc_create_soc_and_ip_translator`, `dc_destroy_soc_and_ip_translator`.
- Dependencies: version enum `dce_version`, DCN401/DCN42 constructors, allocation helpers `kzalloc_obj` and `kfree`.
- Integration role: centralizes the mapping from display IP version to a `translator_funcs` implementation so callers do not need version-specific conditionals.
- Risks: the `default` branch does nothing, but `dc_create_soc_and_ip_translator()` still returns an allocated object; unsupported versions therefore can produce a translator with unset function pointers.
- Study notes: currently only DCN 4.01 and 4.2 are wired here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/Makefile`
- Purpose: build list for the software scaling library (`sspl` / SPL) component.
- Important configuration: `SPL = dc_spl.o dc_spl_scl_filters.o dc_spl_scl_easf_filters.o dc_spl_isharp_filters.o dc_spl_filters.o spl_fixpt31_32.o spl_custom_float.o`, then appended into `AMD_DISPLAY_FILES`.
- Dependencies: kernel AMD display build variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: packages the scaler math, filter assets, fixed-point math, and custom-float helpers into the AMD display build.
- Risks: this file is pure aggregation; missing a source here would silently drop scaler functionality at link time.
- Study notes: the split strongly suggests three layers: core scaler math, filter asset tables, and numeric helper libraries.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.c`
- Purpose: core software scaler pipeline that computes DSCL programming data: recout geometry, scaling ratios, taps, viewport/inits, EASF policy, and iSharp policy/data.
- Important symbols: geometry helpers (`intersect_rec`, `shift_rec`, `calculate_plane_rec_in_timing_active`, `calculate_mpc_slice_in_timing_active`, `calculate_odm_slice_in_timing_active`), scaler stages (`spl_calculate_recout`, `spl_calculate_scaling_ratios`, `spl_calculate_inits_and_viewports`, `spl_get_optimal_number_of_taps`), and public APIs `spl_calculate_scaler_params` / `spl_get_number_of_taps`.
- Dependencies: SPL type/fixed-point infrastructure, filter/EASF/iSharp helpers, callback `spl_calc_lb_num_partitions`, and `dscl_prog_data` layout that mirrors hardware programming fields.
- Integration role: this is the software model that turns plane/stream/ODM/MPC configuration into concrete scaler register payloads for the display pipeline.
- Risks: many coordinate spaces are transformed in sequence, so off-by-one/rounding bugs are plausible; several hard assumptions are only guarded by asserts; `enable_easf()` returns a “skip” boolean despite its name; viewport clamping can mask invalid geometry instead of failing it.
- Study notes: the processing order matters: recout -> ratios -> viewport size -> tap selection -> init/viewport offsets -> DSCL struct -> EASF/iSharp enrichment. The comments around stream-source vs timing-active space are the key conceptual map.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.h`
- Purpose: public header for SPL’s main APIs and black-level constants.
- Important symbols: `BLACK_OFFSET_RGB_Y`, `BLACK_OFFSET_CBCR`, `spl_calculate_scaler_params`, `spl_get_number_of_taps`.
- Dependencies: `dc_spl_types.h`.
- Integration role: narrow front door for the rest of the display code to request full scaler programming or only tap counts.
- Risks: none beyond the fact that the rich behavior is hidden behind a very small API surface.
- Study notes: the header confirms SPL is intended as a reusable calculation library, not just a private helper.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.c`
- Purpose: small utility for coefficient-format conversion.
- Important symbols: `convert_filter_s1_10_to_s1_12`.
- Dependencies: `NUM_PHASES_COEFF` and SPL types from `dc_spl_filters.h`.
- Integration role: bridges generated filter assets stored in S1.10 format to the S1.12 form expected by some programming paths.
- Risks: conversion is a simple `* 4` multiply with no saturation logic; correctness depends on input tables already fitting the wider format.
- Study notes: this is a pure numeric helper; all policy sits elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.h`
- Purpose: header for SPL filter-conversion helpers.
- Important symbols: `NUM_PHASES_COEFF 33`, `convert_filter_s1_10_to_s1_12`.
- Dependencies: `dc_spl_types.h`.
- Integration role: shared definition point for coefficient table sizing and the conversion helper.
- Risks: `NUM_PHASES_COEFF` is part of the implicit filter-table ABI; changing it would ripple through all static filter assets.
- Study notes: tiny file, but it anchors the coefficient table shape used by generated filters.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.c`
- Purpose: stores generated iSharp and blur/scale coefficient tables and provides logic to derive sharpness-adjusted LUTs and bind blur-scale filters into DSCL programming data.
- Important symbols: static tables such as `filter_isharp_1D_lut_3p0x`, `filter_isharp_bs_*`, converted `_s1_12` variants, mutable cache `filter_isharp_1D_lut_pregen`, sharpness mapping tables `sharpness_level_adj`, and APIs `spl_build_isharp_1dlut_from_reference_curve`, `spl_get_pregen_filter_isharp_1D_lut`, `spl_dscl_get_blur_scale_coeffs_64p`, `spl_set_blur_scale_data`.
- Dependencies: SPL fixed-point math, `dc_spl_filters.h`, debug helpers, and `dscl_prog_data`.
- Integration role: supplies the coefficient assets and per-setup sharpness LUTs that `dc_spl.c` injects into the final scaler programming structure.
- Risks: large embedded tables are effectively binary assets with little local validation; pre-generated LUT cache is global mutable state with no visible locking; invalid tap counts only trigger a debug break and `NULL`.
- Study notes: there are both S1.10 and S1.12 blur/scale tables; sharpness level is derived from user level plus optional scale-ratio attenuation before the 1D LUT cache is regenerated.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.h`
- Purpose: public declarations for iSharp/blur-scale filter helpers and setup enums.
- Important symbols: `NUM_SHARPNESS_ADJ_LEVELS`, `struct scale_ratio_to_sharpness_level_adj`, `struct isharp_1D_lut_pregen`, `enum system_setup` (`SDR_NL`, `SDR_L`, `HDR_NL`, `HDR_L`), and APIs for building/querying 1D LUTs and blur-scale coefficient tables.
- Dependencies: `dc_spl_types.h`.
- Integration role: exposes the coefficient/LUT helper layer to the main SPL engine.
- Risks: `enum system_setup` is part of the cache indexing contract in the `.c`; adding modes requires coordinated table changes.
- Study notes: this header makes the split between “filter assets” and “scaler orchestration” explicit.
