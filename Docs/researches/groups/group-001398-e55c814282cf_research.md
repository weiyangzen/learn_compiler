## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calcs.c`
- Purpose: legacy DCN1/DCN1.01 bandwidth validation and programming path. It seeds default SoC/IP “bounding box” values, translates `pipe_ctx` state into DML1 inputs, runs spreadsheet-derived calculations, and writes back clocks, watermarks, RQ/DLG/TTU registers, and pipe-split decisions.
- Important symbols: `dcn10_soc_defaults` and `dcn10_ip_defaults` are the baseline hardware model; `tl_sw_mode_to_bw_defs`, `tl_pixel_format_to_bw_defs`, `swizzle_mode_to_macro_tile_size`, and `tl_lb_bpp_to_int` are enum translation shims; `pipe_ctx_to_e2e_pipe_params()` builds `_vcs_dpi_display_e2e_pipe_params_st`; `dcn_bw_calc_rq_dlg_ttu()` calls `dml1_*` helpers to populate `rq_regs`, `dlg_regs`, and `ttu_regs`; `dcn_validate_bandwidth()` is the main end-to-end validator/programmer.
- Dependencies: tightly coupled to DC core structs (`dc`, `dc_state`, `pipe_ctx`, `resource_pool`), hubbub DCC capability queries, DML1 APIs from `dml1_display_rq_dlg_calc.h`, and formula functions/macros such as `scaler_settings_calculation`, `mode_support_and_system_configuration`, `display_pipe_configuration`, `dispclkdppclkdcfclk_deep_sleep_prefetch_parameters_watermarks_and_performance_calculation`.
- Integration role: this is the bridge between DC display resource assignment and the old DML spreadsheet model. It also owns split/merge behavior via `split_stream_across_pipes()` and hack policies (`hack_disable_optional_pipe_split`, `hack_force_pipe_split`, `hack_bounding_box`) driven by runtime debug flags.
- Risks: behavior depends on many hardcoded spreadsheet constants and policy hacks; unsupported swizzle modes trigger `BREAK_TO_DEBUGGER()`/`ASSERT(0)` rather than graceful fallback; the no-plane validation path clamps source size to 1920x1080, which intentionally validates output timing rather than true native composition cost; watermark programming intentionally collapses to one effective set because of `DEGVIDCN10-254`; there is duplicated assignment of `input->dest.vupdate_offset`.
- Study notes: trace the data flow in order: copy `dc->dcn_soc`/`dc->dcn_ip` into `context->dcn_bw_vars`, populate per-plane arrays, run mode-support/perf calculations, optionally split pipes, then derive `pipe_dlg_param` and `dml_*` register structs. `dcn_bw_sync_calcs_and_dml()` is the synchronization point between driver-owned defaults and the embedded DML instance.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dc_features.h`
- Purpose: compile-time feature manifest for the display block configuration, expressed entirely as preprocessor macros.
- Important symbols/configuration: defines topology and capability counts such as `DC__NUM_DPP 4`, `DC__NUM_OPP 4`, `DC__NUM_OTG 4`, `DC__NUM_PIPES 4`, `DC__NUM_DWB 2`, `DC__NUM_DSC 0`, `DC__ODM_PRESENT 0`, plus many presence flags (`*_PRESENT`, `*_MEM_PG`) and maxima (`*_MAX`). `DC__VOLTAGE_STATES 40` sets the upper bound for ASIC voltage-state tables.
- Dependencies: no code-level dependencies in this file; consumers are whatever headers/C files include it for conditional compilation or static sizing.
- Integration role: acts as generated hardware metadata for DCN1-era builds, complementing runtime resource tables with preprocessor-visible constants.
- Risks: duplication-heavy format (`VALUE`, `VALUE__N`, `INDEX_PRESENT`, `MAX`) is easy to desynchronize if regeneration is wrong; this header encodes a specific ASIC profile, so reusing it across variants without matching runtime data would be hazardous.
- Study notes: treat it as declarative input, not logic. The useful research angle is which dimensions are fixed at compile time versus patched at runtime elsewhere (`dcn_calcs.c`, FPU files, firmware clock tables).

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.c`
- Purpose: DCN10-specific FPU-isolated setup for DML/IP/SoC parameters. The file-level comment explains the kernel FPU containment rule: callers must enter FP protection before invoking these interfaces.
- Important symbols: global DML model structs `dcn1_0_ip` and `dcn1_0_soc`; `dcn10_resource_construct_fp()` mutates `dc->dcn_soc`, `dc->dcn_ip`, and `dc->dml` based on ASIC revision and VRAM channel count.
- Dependencies: `dc_assert_fp_enabled()` from `amdgpu_dm/dc_fpu.h`; ASIC revision helpers like `ASICREV_IS_RV1_F0`; DCN resource/header types from `dcn10_resource.h`.
- Integration role: post-construction patch step for Raven-family variants. It adjusts DPP count and DRAM clock change latency for `DCN_VERSION_1_01`, lowers urgent latency/disables DMCU for RV1 F0, and converts VRAM width into memory-channel-derived bandwidth numbers.
- Risks: mutates shared runtime objects in place; relies on ASIC revision checks and a fallback for an “old sbios bug” when channel count computes to zero; `ASSERT(dc->dcn_soc->number_of_channels < 3)` shows the code assumes only 1 or 2 channels.
- Study notes: compare these runtime patches with `dcn10_soc_defaults`/`dcn10_ip_defaults` in `dcn_calcs.c`; this file is where silicon-variant corrections are layered on top of those defaults.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.h`
- Purpose: minimal public declaration for the DCN10 FPU setup entry point.
- Important symbols: `void dcn10_resource_construct_fp(struct dc *dc);`
- Dependencies: implicit dependency on `struct dc` being visible before inclusion.
- Integration role: exposes the one sanctioned DCN10 FPU-manipulating constructor helper to the rest of the display stack.
- Risks: no local include of the `struct dc` definition, so include ordering matters.
- Study notes: this header is intentionally narrow; all interesting behavior is in the `.c` file and guarded by the FPU-usage contract documented there.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/dcn20_fpu.c`
- Purpose: centralized FPU-enabled DML/DCN2.x bandwidth, watermark, bounding-box, and pipe-population logic for DCN2.0, DCN2.01, and DCN2.1. It replaces the older scalar-array model with richer `display_e2e_pipe_params_st` and DML2-style SoC/IP structures.
- Important symbols/configuration: large static model tables `dcn2_0_ip`, `dcn2_0_nv14_ip`, `dcn2_1_ip` and `dcn2_0_soc`, `dcn2_0_nv14_soc`, `dcn2_0_nv12_soc`, `dcn2_1_soc`; multiple watermark tables (`ddr4_wm_table_*`, `lpddr4_wm_table_*`); key orchestration functions include `dcn20_populate_dml_pipes_from_context()`, `dcn20_calculate_wm()`, `dcn20_calculate_dlg_params()`, `dcn20_validate_bandwidth_fp()`, `dcn21_validate_bandwidth_fp()`, and `dcn21_update_bw_bounding_box_fpu()`.
- Dependencies: broad coupling to resource management, clock manager, hubbub/IOMMU state, link services, writeback, SubVP classification, audio helpers, DML getters like `get_wm_*`, `get_vstartup`, `rq_dlg_get_*`, and bandwidth fast-validate entry points `dcn20_fast_validate_bw`/`dcn21_fast_validate_bw`.
- Integration role: this is the main runtime adapter between `dc_state` and DML for DCN2.x. It populates per-pipe source/destination/scaler/output/writeback descriptors, computes clocks and all watermark sets, patches bounding boxes from firmware/SMU/debug overrides, sets DLG/RQ regs, decides Z-state support, and supports variant-specific clock-table reconstruction.
- Risks: many behavior branches depend on ASIC generation, debug overrides, memory type, and firmware tables; pipe grouping logic (`hsplit_grp`, ODM combine, `pipe_split_from`) is nontrivial and sensitive to split/merge invariants; dummy pstate fallback in `dcn20_validate_bandwidth_fp()` assumes a second validation pass should always succeed and `ASSERT(false)` if not; several helpers only look at `pipes[0]` for voltage/DCF/SOC clock inputs by convention.
- Study notes: follow three layers separately. First, static hardware models and watermark tables. Second, context-to-DML translation (`populate_*_pipes_from_context`, writeback population, swizzle/format mapping). Third, validation/programming flow: fast validate -> calculate WM -> calculate DLG/RQ. DCN2.1 extends the DCN2.0 flow mainly through per-WM-set tables and updated bounding-box reconstruction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/dcn20_fpu.h`
- Purpose: public interface for DCN2.x FPU-contained helpers.
- Important symbols: declarations for pipe population, writeback arbitration, DLG/WM calculation, bounding-box update/cap/patch, DCN20/DCN21 bandwidth validation, WM range programming, DPPCLK adjustment, and DCN2.01 writeback population.
- Dependencies: includes `core_types.h`; requires many forward-declared DC/DML structs and enums from the wider display stack.
- Integration role: defines the callable surface that non-FPU files use after entering FP protection, partitioned by concern: translation, validation, clock-table patching, and watermark setup.
- Risks: the header exposes a wide, generation-mixed API surface (`dcn20_*`, `dcn21_*`, `dcn201_*`), so callers must select the right entry point for the ASIC/version path.
- Study notes: useful as an index into `dcn20_fpu.c`; the naming split mirrors the architectural split between DCN2.0 generic behavior and DCN2.1-specific watermark/bounding-box handling.
