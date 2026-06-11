## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.c`
- Purpose: core DCN3.0 DPP implementation for format conversion, post-CSC/pre-degamma, scaler tap selection, cursor setup, LUT programming, deferred low-power updates, and object construction.
- Important symbols: `dpp30_read_state`, `dpp30_read_reg_state`, `dpp3_program_post_csc`, `dpp3_set_pre_degam`, `dpp3_cnv_setup`, `dpp3_get_optimal_number_of_taps`, `dpp3_program_blnd_lut`, `dpp3_program_shaper`, `dpp3_program_3dlut`, `dcn30_dpp_funcs`, `dpp3_construct`, `dpp3_should_bypass_post_csc_for_colorspace`.
- Dependencies: register access macros from `reg_helper.h`; register/field tables from `dcn30_dpp.h`; fixed-point helpers from `basics/conversion.h`; color-matrix/LUT helpers from `dcn30_cm_common.h`; shared DPP helpers such as `dpp1_*`, `dpp2_*`, `dscl2_calc_lb_num_partitions`.
- Integration role: installs the DCN3.0 `dpp_funcs` vtable and `dpp_caps`, then drives hardware register programming for the display pipe processor.
- Risks: heavy use of hardcoded pixel-format IDs and LUT mode values; multiple optional-register guards (`if (REG(...))`) imply per-ASIC variability; deferred power-down paths assert if mode changed before vupdate; large duplicated RAM-A/RAM-B programming blocks are easy to drift.
- Study notes: the recurring design pattern is double-buffered state selection between RAM A/B or ICSC/COMA, then flipping the active selector on the next frame boundary.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h`
- Purpose: DCN3.0 register catalog and type definitions for DPP register addresses, shifts, masks, runtime object layout, and public function declarations.
- Important symbols: `TO_DCN30_DPP`, `DPP_REG_LIST_DCN30*`, `DPP_REG_FIELD_LIST_DCN3`, `struct dcn3_dpp_registers`, `struct dcn3_dpp_shift`, `struct dcn3_dpp_mask`, `struct dcn3_dpp`.
- Dependencies: extends `dcn20/dcn20_dpp.h` macros and types; the `.c` files depend on these macro-expanded register members matching hardware tables.
- Integration role: this is the ABI layer between per-generation register tables and generic `REG/REG_GET/REG_SET` programming code.
- Risks: visible duplication in macro lists (`CM_GAMCOR_LUT_INDEX`, `CURSOR_CONTROL`) suggests maintenance fragility; prototypes mix `CM` and `cm` naming; end comment guard name does not match the macro exactly.
- Study notes: most DCN3 additions are color-management related: gamcor, blend gamma, shaper/3DLUT power fields, post-CSC, and cursor/format-control fields.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp_cm.c`
- Purpose: DCN3.0 color-management implementation for gamma-correction LUT, CM dealpha/bias, HDR multiplier, and gamut remap programming/readback.
- Important symbols: `dpp3_enable_cm_block`, `dpp30_get_gamcor_current`, `dpp3_program_gamcor_lut`, `dpp3_power_on_gamcor_lut`, `dpp3_program_cm_dealpha`, `dpp3_program_cm_bias`, `dpp3_cm_set_gamut_remap`, `dpp3_cm_get_gamut_remap`.
- Dependencies: `dcn30_dpp.h` register model, `dcn30_cm_common.h` helper routines, and matrix conversion helpers `convert_float_matrix` / `convert_hw_matrix`.
- Integration role: supplies CM callbacks used by `dcn30_dpp_funcs` and later reused by newer generations that keep the same CM block behavior.
- Risks: gamma path has a misspelled helper name (`dpp3_program_gammcor_lut`); gamut-remap logic is partly comment-driven and lightly abstracted; power sequencing changes behavior when `ips_v2_support` is set.
- Study notes: LUT programming is split into metadata register programming via `cm_helper_program_gamcor_xfer_func` and bulk sample writes via `CM_GAMCOR_LUT_DATA`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.c`
- Purpose: DCN3.2 specialization that reuses DCN3.0 logic but changes line-buffer partition math and removes DPP-local BLNDGAM, shaper, and 3DLUT blocks.
- Important symbols: `dscl32_calc_lb_num_partitions`, `dcn32_dpp_funcs`, `dcn32_dpp_cap`, `dpp32_construct`, `dscl32_spl_calc_lb_num_partitions`.
- Dependencies: reuses `dpp3_*`, `dpp1_*`, and `dpp2_*` functions from earlier generations; includes `dcn30_cm_common.h`.
- Integration role: provides the constructor/vtable/caps for DCN3.2 DPP instances and switches block ownership away from DPP for some color stages.
- Risks: duplicated partition code for normal vs SPL scaler data; comments say removed blocks live in MPCC but there is no local enforcement beyond NULL function pointers; helper clamps to 32 while caps advertise `max_lb_partitions = 31`.
- Study notes: LB capacity constants (`970`, `1290`, `1170`, `484`) are hardcoded and vary based on 4:2:0 mode and whether scaling is effectively bypassed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.h`
- Purpose: small public interface for DCN3.2 DPP construction and SPL line-buffer partition calculation.
- Important symbols: `dpp32_construct`, `dscl32_spl_calc_lb_num_partitions`.
- Dependencies: includes both `dcn20_dpp.h` and `dcn30_dpp.h`, so DCN3.2 keeps using the `dcn3_dpp` register/shift/mask types defined for DCN3.0.
- Integration role: exposes the DCN3.2 entry points to the wider display core.
- Risks: no DCN3.2-specific register struct is introduced here, so compatibility relies on DCN3.0 register definitions staying valid.
- Study notes: this header confirms DCN3.2 is mostly a behavioral/vtable fork, not a new register abstraction layer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.c`
- Purpose: DCN3.5 specialization for DPP clock control, FCNV bias/scale programming, FGCG control, and ASIC-revision-specific gating behavior.
- Important symbols: `dpp35_dppclk_control`, `dpp35_program_bias_and_scale_fcnv`, `dcn35_dpp_funcs`, `dpp35_construct`, `dpp35_set_fgcg`.
- Dependencies: reuses `dpp32_construct` and most DCN3.x helper functions; accesses base state as `struct dcn20_dpp` for clock-control fields.
- Integration role: overrides the inherited vtable after DCN3.2 construction and adds DCN3.5-specific clock/power workarounds.
- Risks: deeply nested `if/else` structure in `dpp35_dppclk_control` is easy to misread; revision check `hw_internal_rev < 0x40` is magic-numbered; block-removal comments still mention DCN3.2.
- Study notes: `dpp35_construct` demonstrates the inheritance model used here: construct as DCN3.2 first, then swap function pointers and set generation quirks.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.h`
- Purpose: DCN3.5 register-field extension header and public API declarations.
- Important symbols: `DPP_REG_LIST_SH_MASK_DCN35`, `DPP_REG_FIELD_LIST_DCN35`, `struct dcn35_dpp_shift`, `struct dcn35_dpp_mask`, `dpp35_construct`, `dpp35_dppclk_control`, `dpp35_set_fgcg`.
- Dependencies: builds on `dcn32_dpp.h` and thus on the full DCN3 register stack.
- Integration role: adds the extra shift/mask fields needed for FGCG and display-clock gate-disable programming while keeping the existing register-address struct.
- Risks: `DPP_FGCG_REP_DIS` is listed twice in the mask macro; the trailing include-guard comment is inconsistent.
- Study notes: unlike earlier headers, only shift/mask types are extended here; register addresses still come from `struct dcn3_dpp_registers`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.c`
- Purpose: base DCN4.01 DPP constructor/setup file, plus line-buffer partition helpers for both normal and SPL scaler data.
- Important symbols: `dpp401_read_state`, `dpp401_dpp_setup`, `dcn401_dpp_funcs`, `dcn401_dpp_cap`, `dpp401_construct`, `dscl401_calc_lb_num_partitions`, `dscl401_spl_calc_lb_num_partitions`.
- Dependencies: reuses DCN3 CM helpers (`dpp3_program_gamcor_lut`, `dpp3_set_pre_degam`, `dpp3_program_post_csc`, etc.), DCN35 FCNV bias/scale, and DCN401-specific cursor/scaler functions implemented in sibling files.
- Integration role: creates the DCN4.01 DPP object and wires together old CM pieces with new cursor/DSCL implementations.
- Risks: `dpp401_read_state` is explicitly unfinished; `dpp401_dpp_setup` duplicates large parts of DCN30 setup logic; gamut remap and full-bypass hooks are NULL here.
- Study notes: compared with DCN30, the format-setup path no longer force-disables cursor on 4:2:0 formats in this file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.h`
- Purpose: DCN4.01 register catalog and object/type definitions for new cursor matrix, EASF, iSharp, and split alpha-LUT hardware.
- Important symbols: `TO_DCN401_DPP`, `DPP_REG_LIST_SH_MASK_DCN401_COMMON`, `DPP_REG_FIELD_LIST_DCN401`, `DPP_REG_VARIABLE_LIST_DCN401`, `struct dcn401_dpp_registers`, `struct dcn401_dpp`, `enum dcn401_dscl_mode_sel`.
- Dependencies: layers on `dcn20`, `dcn30`, and `dcn32` headers; consumed by both `dcn401_dpp_cm.c` and `dcn401_dpp_dscl.c`.
- Integration role: defines the register/member ABI required to program DCN4 cursor CSC, scaler enhancement, and iSharp blocks.
- Risks: enormous macro lists are hard to audit; visible duplicated fields like `GAMCOR_MEM_PWR_DIS`; naming mixes CM cursor registers and legacy cursor-top registers.
- Study notes: `ALPHA_2BIT_LUT01/23` split the 2-bit alpha LUT across two registers, unlike earlier generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_cm.c`
- Purpose: DCN4.01 cursor-related color-management implementation.
- Important symbols: `dpp401_set_cursor_attributes`, `dpp401_set_cursor_position`, `dpp401_set_optional_cursor_attributes`, `dpp401_program_cursor_csc`, `dpp401_set_cursor_matrix`.
- Dependencies: `dcn401_dpp.h`, shared `dpp_input_csc_matrix`, `cm_helper_program_color_matrices`, and cursor state fields in `struct dpp`.
- Integration role: supplies DCN401 cursor callbacks reused by the DCN401 and DCN42 vtables.
- Risks: `dpp401_set_cursor_matrix` ignores the caller-provided matrix and always forces bypass; mono cursor colors are hardcoded; several enums/macros at file top are unused in the visible chunk.
- Study notes: cursor CSC follows the same double-buffered A/B matrix pattern used elsewhere, toggling based on `CUR0_MATRIX_MODE_CURRENT`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_dscl.c`
- Purpose: full DCN4.01 scaler implementation, including DSCL mode selection, line-buffer sizing, coefficient programming, EASF, iSharp, and manual scaling.
- Important symbols: `dpp401_dscl_get_dscl_mode`, `dpp401_power_on_dscl`, `dpp401_dscl_set_lb`, `dpp401_dscl_set_scaler_filter`, `dpp401_dscl_set_scl_filter`, `dpp401_dscl_find_lb_memory_config`, `dpp401_dscl_set_manual_ratio_init`, `dpp401_dscl_program_easf`, `dpp401_dscl_program_isharp`, `dpp401_dscl_set_scaler_manual_scale`.
- Dependencies: filter-table getters like `get_filter_*tap_64p`, fixed-point helpers, `dscl_prog_data` when SPL is enabled, and the expanded register set from `dcn401_dpp.h`.
- Integration role: this is the main DCN401/42 DSCL backend used by the vtable to program scaling and enhancement hardware.
- Risks: large stateful function with many side effects; `memcmp` on full `scaler_data` is brittle if padding or irrelevant fields matter; commented-out alternate LB code indicates unfinished cleanup; blur/scale coefficients share RAM with normal scaler coefficients, making ordering important.
- Study notes: the control flow in `dpp401_dscl_set_scaler_manual_scale` is the key path to follow when studying DCN4 scaling behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.c`
- Purpose: DCN4.2 DPP specialization that adds CM histogram support and adapts format setup for split alpha LUT registers.
- Important symbols: `get_hist_rgb_luma_coefs`, `dpp42_dpp_cm_hist_control`, `dpp42_dpp_cm_hist_read`, `dpp42_dpp_setup`, `dcn42_dpp_funcs`, `dpp42_construct`.
- Dependencies: reuses DCN401 read-state/cursor/scaler helpers, DCN35 clock/bias helper, and DCN3 CM helpers for gamma/post-CSC.
- Integration role: extends the DCN401-style DPP with histogram control/read callbacks in the vtable.
- Risks: histogram read accumulates into `hist_out` rather than replacing contents; readiness collapses buffer A/B with a boolean OR, so the active source buffer is not distinguished; setup logic remains largely copy-pasted from DCN401.
- Study notes: histogram RGB-to-Y conversion uses hardcoded s6.12 coefficients for BT.709 vs BT.2020, selected only from color-space enums.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.h`
- Purpose: DCN4.2 register/field extensions for histogram hardware on top of the DCN401 DPP model.
- Important symbols: `TO_DCN42_DPP`, `DPP_REG_LIST_SH_MASK_DCN42_COMMON`, `DPP_REG_FIELD_LIST_DCN42`, `DPP_REG_VARIABLE_LIST_DCN42`, `struct dcn42_dpp_registers`, `struct dcn42_dpp`.
- Dependencies: includes `dcn401_dpp.h` and reuses its field list before appending histogram-related fields.
- Integration role: exposes the additional histogram registers required by `dcn42_dpp.c` and keeps the DCN401 scaler/cursor register surface.
- Risks: macro blocks contain obvious duplicates such as repeated `CM_HIST_DATA` and `GAMCOR_MEM_PWR_DIS`; the header is highly repetitive and easy to desynchronize from hardware specs.
- Study notes: DCN42 keeps the DCN401 object shape but swaps in its own register/shift/mask structs to cover histogram support and split alpha LUT registers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/Makefile`
- Purpose: Kbuild fragment that adds DSC implementation objects to `AMD_DISPLAY_FILES`.
- Important symbols/configuration: `CONFIG_DRM_AMD_DC_FP`, per-generation object groups `DSC_DCN20`, `DSC_DCN35`, `DSC_DCN401`, common `DSC`, `AMD_DAL_DSC`.
- Dependencies: relies on build variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: generation-specific DSC objects are conditionally added when display core floating-point support is enabled; common DSC sources are always appended afterward.
- Risks: no DCN42-specific DSC object appears in the visible file; `DSC_DCN401` uses `+=` instead of `=`, which only makes sense if that variable can be pre-extended elsewhere.
- Study notes: this file is purely build plumbing; source inclusion is explicit rather than auto-discovered by directory layout.
