## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.c`
DCE8 timing-generator implementation is mostly a thin specialization of the DCE11 timing-generator layer: `dce80_timing_generator_program_timing()` adds `program_pix_dur()` for DMIF arbitration timing when not using VBIOS, `dce80_timing_generator_enable_advanced_request()` tweaks `CRTC_START_LINE_CONTROL`, and `dce80_tg_funcs` mostly delegates to `dce110_*` helpers. Important integration points are register-offset derivation via `reg_offsets[]`, `CRTC_REG/DCP_REG/DMIF_REG`, and constructor wiring in `dce80_timing_generator_construct()`. Risks/study notes: this file is inheritance-heavy, so real behavior lives in `dce110_*`; several constants/enums appear unused in the visible slice, and `MAX_V_TOTAL` uses a suspicious `_MASKhw` token while the constructor uses the normal mask.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.h`
Header only exposes the constructor and states the design intent: DCE8 “inherits” from DCE11 timing-generator code. It depends on shared `timing_generator.h`, `grph_object_id.h`, and the opaque `dce110_timing_generator`/offset types defined elsewhere. Study note: almost all semantics are in the parent generation’s code, so this header is mainly ABI glue for resource construction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/Makefile`
Build fragment for DCN1.0 that contributes `dcn10_ipp.o`, `dcn10_hw_sequencer_debug.o`, and `dcn10_cm_common.o` into `AMD_DISPLAY_FILES`. Integration is purely through the AMD DAL make variables `AMDDALPATH` and `AMD_DAL_DCN10`. Study note: the directory contains more source files in this prompt than this makefile lists, so some DCN10 components are either built elsewhere or not part of this specific object list.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.c`
Shared DCN1 color-management helpers program CSC matrices, transfer-function region registers, and convert software transfer curves into hardware PWL/custom-float form. Key entry points are `cm_helper_program_color_matrices()`, `cm_helper_program_xfer_func()`, `cm_helper_convert_to_custom_float()`, `cm_helper_translate_curve_to_hw_format()`, and `cm_helper_translate_curve_to_degamma_hw_format()`; they depend heavily on `reg_helper` macros, fixed-point math, `custom_float`, and `dc_transfer_func`/`pwl_params` layouts. Risks/study notes: many conversions hard-fail with `BREAK_TO_DEBUGGER()`, bounds checking is uneven, fixpoint mode truncates deltas with warning-only precision loss, and the `arr_curve_points` offset-building loop uses unusual `k`/`i` indexing that is worth verifying against the structure layout.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.h`
This header defines the register-description schema that lets the C helpers above stay block-agnostic: `xfer_func_reg`, `color_matrices_reg`, and the field-list macros that generate shift/mask members. It also publishes the CM helper APIs used by DPP/CM blocks in later code. Study note: the macros encode the hardware register contract, so any per-IP block integrating these helpers must populate matching register/field metadata exactly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_dwb.c`
Minimal DCN1 display-writeback controller implementation: `dwb1_get_caps()` advertises a 2-pipe DWB with scaler support, `dwb1_enable()` power-ungates and enables WB, `dwb1_disable()` stops capture, resets the block, and re-enables gating. Integration is through the `dwbc_funcs` vtable and `dcn10_dwbc_construct()`, with all register access abstracted by `dwbc_regs/dwbc_shift/dwbc_mask`. Risks/study notes: functionality is deliberately sparse (`update`, stereo, scaler programming hooks are `NULL`), so higher layers must not assume richer DWB features on DCN1.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_dwb.h`
Header defines DCN1 DWB register-address and field-description macros plus the `dcn10_dwbc` container type. The large `DWBC_COMMON_*` macro sets up the ABI between generated register headers and the generic register helper macros used in `dcn10_dwb.c`. Study note: this file is mostly hardware-description data; correctness depends on macro expansion consistency more than algorithmic logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_hw_sequencer_debug.c`
Debug/telemetry collector for DCN1 hardware state, emitting CSV-like text for hubbub, hubp, request-queue, DLG, TTU, color-management, MPCC, OTG, and clocks. Core symbols are `snprintf_count()`, `dcn10_get_*_state[s]()` helpers, `dcn10_get_hw_state()`, and `dcn10_clear_status_bits()`; integration depends on runtime `dc->res_pool` objects and each block’s `read_state`/clear-underflow callbacks. Risks/study notes: output is buffer-size sensitive but defensive, only active/non-blanked pipes are reported, and this is introspection code rather than programming logic, so its usefulness tracks how fully each block populates its cached state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_hw_sequencer_debug.h`
Public debug header exposing `dcn10_clear_status_bits()` and `dcn10_get_hw_state()`, plus a declaration for `dcn10_log_hw_state()`. Integration is with `struct dc` and a log-buffer context type from core display code. Study note: `dcn10_log_hw_state()` is declared here but not visible in the provided source subset, so its implementation must live elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.c`
Very small constructor/destructor implementation for the input-pixel-processor block. `dcn10_ipp_destroy()` frees the enclosing `dcn10_ipp`, while `dcn10_ipp_construct()` and `dcn20_ipp_construct()` only wire context, instance, vtable, and register metadata; the DCN10 and DCN20 vtables are currently identical. Study note: visible behavior is lifecycle-only, so actual cursor/format programming for IPP is implemented outside this file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.h`
Header describes IPP register lists for DCN10/DCN20/DCN201, field mappings, and the `dcn10_ipp` container with cached cursor attributes. It is the main ABI layer for cursor/color-format register programming and exposes both DCN10 and DCN20 constructors. Risks/study notes: there are visible naming oddities like `CURSOR_SETTINS`, which may mirror HW header names but are worth treating carefully during refactors.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/Makefile`
Build fragment for DCN2.0, adding `dcn20_vmid.o`, `dcn20_dwb.o`, and `dcn20_dwb_scl.o` to the display object list. Integration is identical to other generation makefiles through `AMD_DAL_DCN20` and `AMD_DISPLAY_FILES`. Study note: this subset groups writeback and VMID support as the visible DCN2 additions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.c`
Richer DCN2 writeback controller supporting CNV configuration, runtime updates, stereo flags, warmup, and scaler programming. Important functions are `dwb2_enable()/disable()/update()/is_enabled()`, `dwb2_config_dwb_cnv()`, `dwb2_set_stereo()`, `dwb2_set_new_content()`, `dwb2_set_warmup()`, and `dwb2_set_scaler()`; integration relies on the scaler helpers in `dcn20_dwb_scl.c` and double-buffered CNV update locking. Risks/study notes: luma scaling is explicitly rejected, only chroma subsampling-style scaling is allowed, power-gating code is commented out, and coefficient-bank swapping is conditional on `WBSCL_COEF_RAM_SEL` metadata being populated.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.h`
This header is the hardware-description layer for DCN2 DWB/CNV/WBSCL: large macros enumerate registers, shifts, masks, and exported helper prototypes for scaler programming. It defines the `dcn20_dwbc` container and the field inventory that `REG_UPDATE/GET` calls depend on. Study note: because the scaler and CNV feature set is much larger than DCN1, this header effectively documents the software-visible DWB register ABI for DCN2.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb_scl.c`
Implements DCN2 writeback scaler programming, with a large built-in coefficient table library keyed by tap count and coarse scale-ratio buckets. Main logic lives in `wbscl_get_filter_coeffs_16p()`, `wbscl_set_scaler_filter()`, `dwb_program_horz_scalar()`, and `dwb_program_vert_scalar()`, using fixed31_32 math to derive scale ratios, phase init values, tap counts, and coefficient RAM writes. Risks/study notes: this is binary-tooling-relevant data-heavy code; tap/rate selection errors directly change output quality, and the chroma filter-selection path passes `dc_fixpt_from_int(h_ratio_luma * 2)`/`v_ratio_luma * 2`, which appears to use the register-encoded ratio rather than the original fixed-point ratio and deserves scrutiny.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_vmid.c`
Programs DCN2 GPUVM page-table context registers and waits for hardware acknowledgement. `dcn20_vmid_setup()` writes start/end logical page numbers, page-table depth/block size, then base address last as required by comments; `dcn20_wait_for_vmid_ready()` polls bit 0 of `PAGE_TABLE_BASE_ADDR_LO32` up to ~50 ms. Risks/study notes: timeout only warns/asserts, there is no recovery path, and sequencing correctness matters because the code intentionally avoids `REG_WAIT` due to missing field granularity.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_vmid.h`
Header defines the VMID register list, mask/shift inventory, `dcn20_vmid` container, and setup API. Integration is with generic `vmid.h` types and the register-helper macro model used across DC. Study note: this file is the contract that maps generic page-table config fields onto DCN2 VM context registers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/Makefile`
Build fragment for DCN2.01, adding MPC, OPP, and link-encoder objects. It shows this generation’s visible delta is mostly pipeline/output plumbing rather than the broader block set seen in earlier generations. Study note: no DWB/VMID entries here because those remain under DCN20 in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_link_encoder.c`
DCN2.01 link encoder mostly reuses DCN10/DCN20 behavior but overrides USB-C alt-mode capability logic. `dcn201_link_encoder_get_max_link_cap()` limits combo-PHY links to two lanes when DP-alt is active, `dcn201_link_encoder_is_in_alt_mode()` interprets `RDPCS_PHY_DPALT_DISABLE`, and `dcn201_link_encoder_construct()` populates the base encoder, preferred DIG, VBIOS-derived capabilities, and function table. Risks/study notes: constructor only handles transmitters A/B in the visible switch, which is likely SoC-specific; most protocol behavior is inherited, so debugging requires following the older encoder implementations too.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_link_encoder.h`
Header layers DCN201-specific DPCS register/field metadata on top of the DCN20 link-encoder types and exposes the constructor. It extends mask lists with PHY override and DP-alt fields, and the register list adds indexed raw-lane override registers. Study note: this is mostly register metadata for the overrides used by the C file above.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.c`
DCN2.01 MPC implementation mostly inherits older MPC behavior but adds output rate-control programming. `mpc201_set_out_rate_control()` writes rate-control and optional flow-control fields in `MUX[opp_id]`, `mpc201_init_mpcc()` initializes software MPCC bookkeeping, and `dcn201_mpc_construct()` installs a vtable that mixes `mpc1_*`, `mpc2_*`, and one DCN201-specific function. Study note: integration is strongly polymorphic, so visible logic is only the delta on top of common MPC code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.h`
Header defines the DCN201 MPC register/field additions for output rate and flow control, plus the `dcn201_mpc` container. It reuses DCN2 MPC register lists and only appends the new mux fields. Study note: this file makes clear the generational delta is small and centered on DWB-facing output pacing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_opp.c`
Constructor-only DCN2.01 OPP file that selects a mostly inherited `opp_funcs` table and binds context/register metadata. The vtable uses `opp1_*` for classic formatting/bit-depth operations and `opp2_*` for display pattern generator support. Study note: visible generation-specific behavior is minimal; the file mainly exists to publish the right function table for this IP revision.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_opp.h`
Header aliases DCN20 OPP field definitions for DCN201, defines register-list macros, and declares the `dcn201_opp` container plus constructor. It adds no visible new fields beyond what DCN20 already exposes. Study note: this is a compatibility wrapper more than a new interface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/Makefile`
Build fragment for DCN2.1 that only adds `dcn21_link_encoder.o`. That indicates the visible DCN21 delta in this subset is link-encoder behavior, not a broad pipeline rewrite. Study note: useful for scoping generation-specific investigation quickly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.c`
DCN2.1 link encoder adds explicit PHY acquisition/release and a local MPLL configuration table (`dcn21_mpll_cfg_ref[]`) for DP rates RBR/HBR/HBR2/HBR3. Key logic is `update_cfg_data()`, `dcn21_link_encoder_acquire_phy()`, `dcn21_link_encoder_release_phy()`, and the DP enable/disable overrides that either defer to VBIOS execution or program the encoder directly when `avoid_vbios_exec_table` is set. Risks/study notes: USB-C alt-mode handshaking is timing-sensitive and uses `udelay(40)`, failure paths can leak an acquired PHY if `update_cfg_data()` fails after acquisition, and most of the actual PHY programming still lives in inherited helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.h`
Header defines the `dcn21_link_encoder` wrapper with embedded `phy_seq_cfg`, plus extensive mask/register macros for PHY fuse, DP-alt, and soft-reset controls. It also declares the DCN21 DP-output enable override and constructor. Risks/study notes: `LINK_ENCODER_MASK_SH_LIST_DCN21` visibly mixes what look like register-address macros (`SRI`, `SR`) into a mask-list macro and references `id` without defining it, which is unusual enough to merit verification where this macro is expanded.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/Makefile`
Build fragment for DCN3.0 that adds VPG, AFMT, CM-common, and MMHubbub objects. Integration matches prior generation makefiles. Study note: this subset exposes DCN3 changes in audio formatting, color-management curve handling, and MMHubbub writeback memory plumbing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.c`
Implements HDMI/DP audio formatter control for DCN3: `afmt3_setup_hdmi_audio()`, `afmt3_setup_dp_audio()`, `afmt3_se_audio_setup()`, `afmt3_audio_mute_control()`, and `afmt3_audio_info_immediate_update()`. Important local logic is `speakers_to_channels()`, which maps `audio_speaker_flags` to CEA channel allocation, while integration happens through an AFMT vtable and optional `afmt_poweron/afmt_powerdown` hooks. Risks/study notes: channel mapping policy is hard-coded, some register comments imply provisional settings, and mute behavior toggles both packet transmission and optional power state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.h`
Header defines the AFMT register set, field metadata, AFMT vtable, base `afmt` type, and DCN30 container/constructor. Unlike many other headers here, it introduces a standalone mini-interface rather than only metadata for an existing generic block. Study note: optional power hooks in `struct afmt_funcs` explain why the C file checks for `afmt_poweron/afmt_powerdown` before touching memory-power state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_cm_common.c`
DCN3 color-management helper layer updates the DCN1 CM logic for new hardware semantics: `cm_helper_program_gamcor_xfer_func()` writes different region-end fields, `cm3_helper_translate_curve_to_hw_format()` supports `TRANSFER_FUNCTION_HLG` and DCN3’s 257-point model, and `cm3_helper_convert_to_custom_float()` adapts end-point/base conversions for the newer LUT format. Risks/study notes: fixpoint and floating LUT paths diverge more sharply than DCN1, out-of-bounds failures often return `false` silently, and `is_rgb_equal()` is a useful hint that some later programming paths may special-case grayscale-equivalent LUTs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.c`
DCN3 MMHubbub writeback-memory implementation programs warmup DMA, frame-buffer addresses/sizes, arbitration, and watermarks for MCIF writeback. Key functions are `mmhubbub3_warmup_mcif()`, `mmhubbub3_config_mcif_buf()`, `mmhubbub3_config_mcif_arb()`, and the constructor; they integrate with generic DCN2 helpers for enable/disable/IRQ/dump and use address-packing macros `MCIF_ADDR/MCIF_ADDR_HIGH`. Risks/study notes: address alignment/bit slicing is hardware-specific and ABI-relevant, warmup uses a blocking `REG_WAIT`, and buffer sizing assumes pitch is 256-byte aligned and frame size can be expressed as `(pitch >> 8) * height`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.h`
Header contains the large DCN3 MMHubbub/MCIF register inventory, mask lists, field lists, and `dcn30_mmhubbub` container. It extends DCN2 writeback metadata with high-address registers, warmup control, and DRAM-speed-change timing fields. Study note: because this header bridges both `MCIF_WB` and `MMHUBBUB` namespaces, it is central to understanding how writeback buffer management moved deeper into the memory hub on DCN3.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_opp.h`
This header is only a thin macro wrapper that defines `OPP_REG_LIST_DCN30` as the DCN10 OPP list plus DPG and `FMT_422_CONTROL`. No constructor or field definitions are visible here, so its role is purely compile-time register-list composition for DCN3 OPP code elsewhere. Study note: it is a metadata shim, not an implementation unit.
