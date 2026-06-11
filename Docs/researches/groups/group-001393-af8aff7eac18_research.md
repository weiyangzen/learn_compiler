## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.c`
- Purpose: DCE11 underlay/UNP memory-input implementation that programs surface addresses, tiling, size/rotation, pixel format, page-table behavior, arbitration/watermarks, and flip state for video/underlay planes.
- Important symbols: `set_flip_control`, `program_pri_addr_l/c`, `program_tiling`, `program_size_and_rotation`, `program_pixel_format`, `dce_mem_input_v_program_pte_vm`, `dce_mem_input_v_program_display_marks`, `dce110_allocate_mem_input_v`, and the `dce110_mem_input_v_funcs` vtable.
- Dependencies: raw MMIO helpers from `dm_services.h`; DCE11 and GMC 8.2 register/mask headers; DAL types like `dc_plane_address`, `dc_tiling_info`, `plane_size`, `dce_watermarks`, `mem_input`, and `dce_mem_input`.
- Integration role: fills `mem_input_funcs` for the underlay path via `dce110_mem_input_v_construct`; higher layers call this through the generic `mem_input` interface rather than directly.
- Risks: many hard-coded register values (`0xff` request limits, `0x4000800` arbitration); unsupported address types hit `BREAK_TO_DEBUGGER`; `flip_immediate`, `dcc`, `horizotal_mirror`, and `stutter_enter` are ignored; PTE settings derive from coarse static tables and default fallbacks.
- Study notes: luma/chroma are programmed separately; video formats only special-case 4:2:0 in `UNP_GRPH_CONTROL_EXP`; “pending” flip completion is inferred from `UNP_GRPH_UPDATE` and only then copies `request_address` into `current_address`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.h`
- Purpose: public constructor declaration for the DCE11 underlay memory-input object.
- Important symbols: `dce110_mem_input_v_construct(struct dce_mem_input *, struct dc_context *)`.
- Dependencies: generic `mem_input.h` plus DCE-specific `dce_mem_input.h`.
- Integration role: lets resource-creation code instantiate the underlay-specific `dce_mem_input` and bind the vtable from the `.c` file.
- Risks: header exposes only construction, so behavior must be understood from the implementation and base interfaces.
- Study notes: no local structs/macros beyond include guard; this file is purely glue.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_csc_v.c`
- Purpose: programs underlay/output-pipe color-space conversion, including input CSC, output CSC, graphics CSC mode selection, and denormalization setup.
- Important symbols: `global_color_matrix`, `input_csc_matrix`, `program_color_matrix_v`, `configure_graphics_mode_v`, `program_input_csc`, `set_Denormalization`, `dce110_opp_v_set_csc_default`, `dce110_opp_v_set_csc_adjustment`.
- Dependencies: DCE11 CSC register headers, `dce110_transform_v.h`, DAL color-space/depth enums, `out_csc_color_matrix`, `default_adjustment`.
- Integration role: exported callbacks are wired into `transform_funcs` in `dce110_transform_v.c`; this is the CSC programming layer for the underlay transform/OPP path.
- Risks: limited color-space support paths return `false`; several comments note incomplete correctness (`TODO: correct values below`, denorm depth note, underlay 10+ bit limitation); matrix bank switching relies on alternating set A/B logic.
- Study notes: output CSC uses fixed-point register encodings (mostly S2.13/S0.13); input CSC forces `INPUT_CSC_INPUT_TYPE=2` based on an 8-bit-only underlay assumption.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_regamma_v.c`
- Purpose: manages underlay regamma LUT power, region/segment programming, and piecewise-linear LUT upload.
- Important symbols: `power_on_lut`, `set_bypass_input_gamma`, `configure_regamma_mode`, `regamma_config_regions_and_segments`, `program_pwl`, `dce110_opp_program_regamma_pwl_v`, `dce110_opp_power_on_regamma_lut_v`, `dce110_opp_set_regamma_mode_v`.
- Dependencies: DCE11 gamma/register headers, `dce110_transform_v.h`, `pwl_params`, `gamma_curve`, `pwl_result_data`.
- Integration role: exposes regamma hooks consumed by the underlay transform vtable.
- Risks: `configure_regamma_mode` computes `mode` but writes `0` to `mmGAMMA_CORR_CONTROL`, which looks suspicious; `dce110_opp_set_regamma_mode_v` is a stub; retry/poll loops are shallow.
- Study notes: upload sequence is region config -> bypass input gamma -> power LUT -> write PWL -> enable regamma -> return LUT power control to auto.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.c`
- Purpose: minimal constructor for a DCE11 underlay OPP object.
- Important symbols: static `funcs` vtable with `opp_set_dyn_expansion`, `opp_destroy`, `opp_program_fmt`, `opp_program_bit_depth_reduction`; `dce110_opp_v_construct`.
- Dependencies: `dce/dce_opp.h`, `dce110_opp_v.h`, DCE11 register headers, generic `dm_services.h`.
- Integration role: binds base `opp_funcs` for underlay OPP instances; most behavior is inherited from generic DCE OPP helpers referenced in the vtable.
- Risks: file itself contains no specialized underlay logic beyond construction, so feature coverage depends on external generic implementations not shown here.
- Study notes: CSC/regamma hooks are not attached here; those are attached through transform callbacks instead.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.h`
- Purpose: declaration header for the DCE11 underlay OPP constructor.
- Important symbols: `dce110_opp_v_construct(struct dce110_opp *, struct dc_context *)`.
- Dependencies: `dc_types.h`, `opp.h`, `core_types.h`.
- Integration role: included by resource code that creates/configures the underlay OPP object.
- Risks: no underlay-specific API beyond construction; behavior is intentionally opaque behind base interfaces.
- Study notes: comment hints at “underlay callbacks” but none are declared here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.c`
- Purpose: primary DCE11 timing-generator implementation for normal display pipes, covering mode programming, blanking, DRR, synchronization, test patterns, blank control, and CRC.
- Important symbols: `dce110_timing_generator_program_timing_generator`, `dce110_timing_generator_program_blanking`, `dce110_timing_generator_validate_timing`, `dce110_timing_generator_set_drr`, GSL/reset-trigger helpers, CRC helpers, and `dce110_tg_funcs`.
- Dependencies: DCE11 CRTC/DCP register headers, BIOS hooks via `tg->bp->funcs`, DAL timing/color/test-pattern/CRC structs, `dce110_timing_generator.h`.
- Integration role: this is the main per-CRTC backend for DCE11; constructor fills a `timing_generator_funcs` vtable and stores register offsets for pipe-relative access.
- Risks: explicit rejection of interlace and all 3D in validation; several magic constants and hardware workarounds; many loops depend on live counters and can spin until hardware stalls are detected.
- Study notes: `use_vbios` selects full AtomBIOS timing programming vs direct blanking register writes; `is_two_pixels_per_container` only treats YCbCr420 specially in this generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.h`
- Purpose: interface and shared data definitions for DCE11 timing generators.
- Important symbols: GSL delay macros, `trigger_source_select`, `trigger_polarity_select`, `dce110_timing_generator_offsets`, `struct dce110_timing_generator`, `DCE110TG_FROM_TG`, and the full function prototypes.
- Dependencies: generic `timing_generator.h`, controller IDs from `grph_object_id.h`.
- Integration role: common header used by DCE11, DCE11 underlay, DCE12, and DCE6 implementations that reuse the same base object layout and APIs.
- Risks: comments indicate cross-generation assumptions about matching register layouts; struct contains fields only some generations use (`derived_offsets`, DCE12 minimums).
- Study notes: good map of which capabilities the timing-generator abstraction exposes in DAL.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator_v.c`
- Purpose: DCE11 underlay timing-generator variant using `CRTCV*` registers rather than primary `CRTC*` registers.
- Important symbols: `dce110_timing_generator_v_enable_crtc`, `_program_blanking`, `_enable_advanced_request`, `_set_blank`, `_set_colors`, and `dce110_tg_v_funcs`.
- Dependencies: shared DCE11 TG header plus underlay-specific header `dce110_timing_generator_v.h`; DCE11 `CRTCV` register definitions; logger macros for unsupported paths.
- Integration role: provides a reduced-capability timing generator for `CONTROLLER_ID_UNDERLAY0`.
- Risks: many features are absent or explicitly unsupported (`get_position = NULL`, timing sync/GSL/reset trigger log errors, no VGA handling); one write in enable path targets `mmCRTCV_MASTER_UPDATE_MODE` twice, likely intended to touch a different register.
- Study notes: reuses generic validation from `dce110_tg_validate_timing`; underlay still supports blanking, colors, frame counting, and advanced request programming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator_v.h`
- Purpose: constructor declaration for the DCE11 underlay timing generator.
- Important symbols: `dce110_timing_generator_v_construct`.
- Dependencies: relies on `struct dce110_timing_generator` from included consumers; this header itself declares no includes.
- Integration role: lets resource setup instantiate the underlay TG object.
- Risks: implicit type dependency means includers must already have the base struct visible.
- Study notes: deliberately minimal wrapper header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.c`
- Purpose: underlay transform/scaler implementation for DCE11, including viewport math, overscan, scaling ratios, filter programming, line-buffer setup, and pixel storage depth.
- Important symbols: `calculate_viewport`, `setup_scaling_configuration`, `program_multi_taps_filter`, `calculate_inits`, `dce110_xfmv_set_scaler`, `dce110_xfmv_set_pixel_storage_depth`, and `dce110_xfmv_funcs`.
- Dependencies: `dce110_transform_v.h`, DCE11 scaler/LB registers, shared filter helpers like `get_filter_4tap_64p`, fixed-point helpers like `dc_fixpt_u2d19`, CSC/regamma callbacks from sibling files.
- Integration role: central underlay transform object; its vtable ties together scaler programming plus CSC/regamma operations from the OPP helper files.
- Risks: initialization math is simplistic (`integer=1` and direct ratio conversion); only a few tap counts are supported; 4:2:0 handling is special-cased; unsupported pixel depth hits `BREAK_TO_DEBUGGER`.
- Study notes: coefficient RAM power-gating is explicitly managed during filter writes; filter programming is skipped if the chosen coefficient tables match cached pointers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.h`
- Purpose: declarations for the DCE11 underlay transform and its companion CSC/regamma entry points.
- Important symbols: `LB_TOTAL_NUMBER_OF_ENTRIES`, `LB_BITS_PER_ENTRY`, `dce110_transform_v_construct`, and the exported `dce110_opp_*_v` helpers.
- Dependencies: `../dce/dce_transform.h`, transform/CSC/regamma related base types.
- Integration role: shared header connecting the transform implementation with the CSC and regamma source files.
- Risks: mixes transform and OPP-adjacent declarations in one header, so coupling is fairly tight.
- Study notes: line-buffer constants explain the hard-coded `1712` and `144` used in the scaler implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/Makefile`
- Purpose: build fragment for the DCE112 display block subset.
- Important symbols/configuration: suppresses `-Woverride-init` for `dce112_resource.o`; defines `DCE112 = dce112_compressor.o`; appends that object into `AMD_DISPLAY_FILES`.
- Dependencies: relies on `AMDDALPATH` and the higher-level kernel AMD display make system.
- Integration role: only the compressor object from this directory is included in the visible subset.
- Risks: warning suppression may hide designated-initializer conflicts in the excluded resource file.
- Study notes: this subset exposes DCE112 compression support but not a full directory inventory.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c`
- Purpose: implements DCE11.2 frame-buffer compression (FBC) and low-power tiling (LPT) control, including capability setup, enable/disable, compressed-surface programming, and invalidation triggers.
- Important symbols: `reg_offsets`, `lpt_size_alignment`, `lpt_memory_control_config`, `dce112_compressor_power_up_fbc`, `dce112_compressor_enable_fbc`, `dce112_compressor_disable_fbc`, `dce112_compressor_program_lpt_control`, `dce112_compressor_set_fbc_invalidation_triggers`, `dce112_compressor_construct/create/destroy`.
- Dependencies: DCE11.2 and GMC 8.1 register headers, BIOS panel-info query, logger interface, `compressor` base types from `dce112_compressor.h`.
- Integration role: backend object for compressed framebuffer support, keyed to display pipe instance through per-pipe register offsets.
- Risks: heavy dependence on hardware options/state initialized elsewhere (`memory_bus_width`, bank/channel geometry); enable logic has hard-coded constraints (`paths_num < 2`, one-channel LPT, resolution threshold); several warnings rather than hard failures on invalid config.
- Study notes: FBC enable toggles `FBC_GRPH_COMP_EN` off/on again as a hardware workaround; compressed pitch is derived from 256-pixel chunk alignment and assumes 1:1 compression bookkeeping.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.h`
- Purpose: public declarations for the DCE112 compressor object and its FBC/LPT APIs.
- Important symbols: `TO_DCE112_COMPRESSOR`, `struct dce112_compressor_reg_offsets`, `struct dce112_compressor`, and all `dce112_compressor_*` functions.
- Dependencies: base compressor definition from `../inc/compressor.h`.
- Integration role: interface used by resource-management code to create, control, and destroy FBC/LPT support.
- Risks: base object contains many required fields/options not documented here; callers must initialize broader compressor state correctly.
- Study notes: the wrapper struct only adds register offsets, so most state lives in the inherited `struct compressor`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/Makefile`
- Purpose: build fragment for the DCE120 subset.
- Important symbols/configuration: suppresses `-Woverride-init` for `dce120_resource.o`; builds only `dce120_timing_generator.o`; appends it to `AMD_DISPLAY_FILES`.
- Dependencies: same AMD display make infrastructure as other DCE directories.
- Integration role: wires the DCE12 timing-generator implementation into the driver build.
- Risks: warning suppression again applies to a resource file not shown here.
- Study notes: no compressor/scaler objects from DCE120 are visible in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- Purpose: DCE12/SOC15 timing-generator implementation, modernizing DCE11 logic to `soc15` offset-based register access and adding stricter timing validation.
- Important symbols: `CRTC_REG_UPDATE/SET` macros, `dce120_timing_generator_validate_timing`, `_enable_crtc`, `_setup_global_swap_lock`, `_set_drr`, `_set_test_pattern`, CRC helpers, and `dce120_tg_funcs`.
- Dependencies: SOC15 register access helpers/macros, DCE12 offset/sh-mask headers, Vega10 IP offsets, shared DCE110 timing-generator structures and helpers.
- Integration role: generation-specific TG backend that reuses the DCE110 object layout while overriding register access and some constraints/behaviors.
- Risks: some helper macros look inconsistent (`_4`/`_5` forward `n=3`); several paths still delegate to DCE110 helpers, so behavior is mixed-generation; comments note open questions (`TODO Why this value here ?`).
- Study notes: validation adds minimum vertical blank and sync-width checks; test-pattern and CRC logic are structurally the DCE11 design ported to SOC15 MMIO primitives.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.h`
- Purpose: declaration header for the DCE120 timing-generator constructor.
- Important symbols: `dce120_timing_generator_construct`.
- Dependencies: generic `timing_generator.h`, controller IDs, and shared DCE110 TG definitions.
- Integration role: exposes DCE12 constructor while reusing DCE110’s base struct and offset type.
- Risks: inheritance-by-struct-reuse couples DCE12 closely to DCE11 header layout.
- Study notes: small header because most shared interface comes from `dce110_timing_generator.h`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce60/Makefile`
- Purpose: build fragment for the DCE6.0 subset.
- Important symbols/configuration: suppresses `-Woverride-init` for `dce60_resource.o`; builds `dce60_timing_generator.o`; appends it to `AMD_DISPLAY_FILES`.
- Dependencies: standard AMD display build variables.
- Integration role: includes the DCE6 timing-generator adaptation in the build.
- Risks: same warning-suppression caveat as other make fragments.
- Study notes: only timing-generator support is visible for DCE6 here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce60/dce60_timing_generator.c`
- Purpose: DCE6 timing-generator implementation built largely by reusing DCE110 logic, with register-offset tables and a few generation-specific overrides.
- Important symbols: `reg_offsets`, `program_pix_dur`, `program_timing`, `dce60_timing_generator_enable_advanced_request`, `dce60_configure_crc`, and `dce60_tg_funcs`.
- Dependencies: DCE6 register headers, shared DCE110 timing-generator code/header, DAL timing types, logger interface.
- Integration role: compatibility layer that maps DCE6 hardware onto the newer timing-generator abstraction; constructor fills both direct and derived offsets.
- Risks: several functions simply inherit DCE110 behavior even though hardware differs; CRC support is effectively a no-op because DCE6 lacks `CRTC_CRC_CNTL`; `derived_offsets` are set, but visible code still mostly uses `offsets`.
- Study notes: if `use_vbios` is false, it programs pipe pixel duration before delegating to the shared timing-programming path; DCE6 advanced-request handling differs because `CRTC_PREFETCH_EN` lives in `CRTC_CONTROL`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce60/dce60_timing_generator.h`
- Purpose: declaration header for the DCE6 timing-generator constructor.
- Important symbols: `dce60_timing_generator_construct`.
- Dependencies: `timing_generator.h`, controller IDs, shared DCE110 offset/struct types expected by the constructor signature.
- Integration role: exposes the DCE6-specific constructor to resource code.
- Risks: header comment correctly notes “inherits from DCE11.0”, so consumers must understand the reused object layout.
- Study notes: minimal wrapper around the shared timing-generator abstraction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/Makefile`
- Purpose: build fragment for the DCE8.0 subset visible here.
- Important symbols/configuration: suppresses `-Woverride-init` for `dce80_resource.o`; builds `dce80_timing_generator.o`; appends it to `AMD_DISPLAY_FILES`.
- Dependencies: AMD display make infrastructure and an unseen `dce80_timing_generator.o` source file.
- Integration role: declares that DCE8.0 contributes timing-generator support to the overall display build.
- Risks: no implementation file is shown, so behavior cannot be inferred beyond object inclusion and warning suppression.
- Study notes: this is purely build wiring in the visible prompt.
