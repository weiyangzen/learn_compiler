## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.h`
- Purpose: header-only register map and constructor surface for the DCE input pixel processor (`struct dce_ipp`), wrapping the generic `input_pixel_processor` from `ipp.h`.
- Important symbols: `TO_DCE_IPP`, `IPP_*_REG_LIST_*` macros for per-ASIC register lists, `IPP_*_MASK_SH_LIST_*` macros for field masks/shifts, and `IPP_REG_FIELD_LIST(type)` which drives both `dce_ipp_shift` and `dce_ipp_mask`.
- Dependencies/integration: depends on `ipp.h`, `container_of`, and register-generation macros like `SRI`/`SRI`; this header is the schema that ASIC-specific source files use to populate `dce_ipp_registers`, `dce_ipp_shift`, and `dce_ipp_mask`.
- Risks/study notes: heavily macro-driven and split by ASIC generation (`DCE60`, `DCE100`, `DCE110`, `DCE120`); correctness depends on matching the right register list/mask list pair. `CONFIG_DRM_AMD_DC_SI` gates DCE6 support, so build configuration changes the ABI surface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.c`
- Purpose: main DCE link-encoder implementation for DP/HDMI/DVI/LVDS/analog bring-up, training-pattern programming, MST allocation, HPD, AUX init, and encoder capability validation.
- Important symbols: function tables `dce110_lnk_enc_funcs` / `_no_hpd` and DCE6 variants; helpers like `link_transmitter_control`, `configure_encoder`, `aux_initialize`, `dce110_link_encoder_dp_set_phy_pattern`, and `dce110_link_encoder_update_mst_stream_allocation_table`.
- Dependencies/integration: sits between `struct link_encoder` and VBIOS/hardware. It consumes `dc_bios` callbacks (`transmitter_control`, `encoder_control`, `get_encoder_cap_info`), register helpers (`REG_UPDATE`, `REG_SET`, `REG_GET`), GPIO/HPD helpers, and timing/link-setting structs from display core headers.
- Visible behavior: constructor chooses function table based on HPD register availability, derives preferred DIG engine from transmitter ID, and patches feature flags from BIOS capability info; runtime paths program DP test patterns, set lane voltage/pre-emphasis, validate stream timing against encoder capabilities, and switch DIG backend/frontend routing.
- Risks: `dce110_link_encoder_enable_hpd` and `dce110_link_encoder_disable_hpd` modify a local `value` but never write it back, so HPD enable/disable appears ineffective in this file. `enable_hpd` also reads `DC_HPD_EN` from `hpd_enable` instead of the register `value`, which looks wrong. MST allocation waits up to `DP_MST_UPDATE_MAX_RETRY` but reports no failure if the hardware never clears the update bits.
- Study notes: DCE6 support is mostly forked in small helper variants that omit newer registers (`DP_DPHY_SCRAM_CNTL`, etc.); reviewing the function tables is the fastest way to see generation-specific behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.h`
- Purpose: register/field schema and public interface for `dce110_link_encoder`.
- Important symbols: `AUX_REG_LIST`, `HPD_REG_LIST`, `LE_*_REG_LIST` macros per generation, register structs `dce110_link_enc_registers`, `dce110_link_enc_aux_registers`, `dce110_link_enc_hpd_registers`, and wrapper struct `dce110_link_encoder`.
- Dependencies/integration: depends on `link_encoder.h`; this header is the contract between ASIC-specific register tables and the implementation in `dce_link_encoder.c`.
- Risks/study notes: multiple reg-list variants differ subtly by generation (`DCE60`, `DCE80`, `DCE100`, `DCE110`, `DCE120`), so wrong table selection would misaddress hardware. `dce110_link_encoder_validate_wireless_output` is declared here but not defined in the provided source subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.c`
- Purpose: memory-input implementation for programming graphics surface layout, VM/PTE behavior, flips, DMIF allocation, and watermarking across DCE generations.
- Important symbols: `pte_settings` lookup table, format/tiling classifiers `get_mi_bpp` and `get_mi_tiling`, watermark helpers, `program_tiling`, `program_grph_pixel_format`, `dce_mi_program_surface_flip_and_addr`, and constructor families `dce_mem_input_construct` / `dce112_...` / `dce120_...`.
- Dependencies/integration: built on `dce_mem_input.h`, `reg_helper.h`, `basics/conversion.h`, and generic `mem_input` callbacks. The `mem_input_funcs` tables are the integration point used by the display pipe.
- Generation split: DCE6 omits HW rotation and some watermark registers; DCE11.2/DCE12 add more watermark slots and urgent-level/stutter-entry programming. Capability detection is partly runtime via `masks->...` presence, not only compile-time.
- Risks: `get_dmif_switch_time_us` has `if (!h_total || v_total || !pix_clk_khz)`, which makes the fallback path trigger whenever `v_total` is nonzero; that looks like a logic bug. `program_grph_pixel_format` only marks `ABGR16161616F` as floating while `ARGB16161616F` falls through without setting `floating`, matching the in-code comment that this is suspicious.
- Study notes: address programming always writes high address registers first, and flip programming uses `GRPH_UPDATE_LOCK` plus `GRPH_SURFACE_UPDATE_H_RETRACE_EN` to choose immediate vs retrace-synced behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.h`
- Purpose: register lists, field lists, and object layout for DCE memory input blocks.
- Important symbols: `MI_DCE*_REG_LIST` macros, `MI_*_MASK_SH_LIST` macros, `MI_REG_FIELD_LIST(type)`, and structs `dce_mem_input_registers`, `dce_mem_input_shift`, `dce_mem_input_mask`, `dce_mem_input`, `dce_mem_input_wa`.
- Dependencies/integration: depends on `dc_hw_types.h` and `mem_input.h`; provides the register-address and mask/shift inventory consumed by `dce_mem_input.c`.
- Risks/study notes: this header mixes compile-time generation gating (`CONFIG_DRM_AMD_DC_SI`) with runtime feature probing via mask presence. `wa.single_head_rdreq_dmif_limit` shows that per-ASIC workarounds are expected to be injected through the object, not hardcoded into the implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_opp.c`
- Purpose: output pixel processor / formatter programming for truncation, dithering, clamping, pixel encoding, dynamic expansion, and YCbCr420 formatter memory setup.
- Important symbols: `set_truncation`, `set_spatial_dither`, `set_temporal_dither`, `dce110_opp_set_clamping`, `set_pixel_encoding`, `program_formatter_420_memory`, `dce110_opp_program_fmt`, plus DCE6-specific reduced-feature variants.
- Dependencies/integration: depends on `dce_opp.h`, `reg_helper.h`, `dm_services.h`, and conversion helpers; exports an `opp_funcs` table that plugs into generic `output_pixel_processor`.
- Visible behavior: programs formatter state in a fixed order, with YCbCr420 requiring FMT memory source/power setup and a resync FIFO phase-lock clear/wait sequence. Dynamic expansion is only enabled for HDMI/DP signals and certain color depths.
- Risks: a number of capability paths are mask-guarded, so partially populated mask tables change behavior materially. DCE6 programmable clamp mode enables programmable clamping but, per comment, does not program component limit registers. Several large enums/constants at file top are unused in the provided code.
- Study notes: the code resets each reduction mode before enabling it, which makes the intended register baseline easy to follow when tracing output corruption.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_opp.h`
- Purpose: register schema, field lists, object definition, and public formatter/OPP APIs for DCE OPP blocks.
- Important symbols: `OPP_*_REG_LIST` and `OPP_COMMON_MASK_SH_LIST_*` macros by generation, `OPP_REG_FIELD_LIST(type)`, `dce_opp_registers`, `dce_opp_shift`, `dce_opp_mask`, `struct dce110_opp`, and constructors/destructor.
- Dependencies/integration: depends on `dc_types.h`, `opp.h`, and `core_types.h`; this is the binding layer between generation-specific register definitions and `dce_opp.c`.
- Risks/study notes: DCE120 uses fully qualified field names (`FMT0_*`) instead of the generic DCE naming used elsewhere, so field-table mixups would be easy. The header exposes only formatter-related behavior; LUT/regamma symbols hinted by constants in the `.c` file are not surfaced here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.c`
- Purpose: panel/backlight control implementation around PWM registers and panel power-sequencing state.
- Important symbols: `dce_get_16_bit_backlight_from_pwm`, `dce_panel_cntl_hw_init`, `dce_is_panel_backlight_on`, `dce_is_panel_powered_on`, `dce_driver_set_backlight`, and `dce_panel_cntl_construct`.
- Dependencies/integration: depends on `panel_cntl.h`, `dce_panel_cntl.h`, `atom.h`, register helpers, and display core types. It exposes a `panel_cntl_funcs` table to the generic panel control abstraction.
- Visible behavior: `hw_init` restores cached PWM state if BIOS left registers inconsistent, asserts driver ownership through `BIOS_SCRATCH_2`, enables PWM output, unlocks PWM group registers, and returns the current backlight level. Backlight writes use lock/update-pending sequencing.
- Risks: the file assumes one `pwrseq_inst` path in constructor (`base.pwrseq_inst = 0`) regardless of `init_data->inst`. PWM math depends on bit-count/register encoding being correct; if BIOS programs odd values, the recovery path falls back to hardcoded defaults.
- Study notes: this file is stateful through `stored_backlight_registers`; suspend/resume or firmware handoff bugs are likely to show up here first.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.h`
- Purpose: register definitions and object layout for DCE/DCN panel control blocks.
- Important symbols: `DCE_PANEL_CNTL_REG_LIST`, `DCN_PANEL_CNTL_REG_LIST`, `DCE_PANEL_CNTL_MASK_SH_LIST`, `DCE_PANEL_CNTL_REG_FIELD_LIST(type)`, and structs `dce_panel_cntl_registers`, `dce_panel_cntl_shift`, `dce_panel_cntl_mask`, `dce_panel_cntl`.
- Dependencies/integration: depends on `panel_cntl.h`; provides the register and field metadata consumed by `dce_panel_cntl.c`.
- Risks/study notes: the header supports both DCE-style absolute register naming and DCN `BASE(...) + mm...` addressing. That makes the same implementation usable across families, but also means wrong register-table selection would silently target the wrong MMIO space.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_scl_filters.c`
- Purpose: compiled-in scaler filter coefficient tables plus small selectors that choose a table based on scaling ratio and tap count.
- Important symbols: many `filter_*tap_*p_*` constant arrays, and selector helpers `get_filter_2tap_16p`, `get_filter_3tap_16p`, `get_filter_4tap_64p`, etc.
- Dependencies/integration: depends on `transform.h` and fixed-point helpers/macros like `dc_fixpt_one` and `dc_fixpt_from_fraction`; likely consumed by scaler programming code elsewhere.
- Visible behavior: selection thresholds are coarse ratio buckets: `<1.0`, `<4/3`, `<5/3`, else final table. Only 2-tap tables are ratio-independent.
- Risks: no bounds/metadata are carried with the returned pointer, so callers must know exact table layout by convention. This file is data-heavy and correctness-sensitive; accidental reordering or size mismatch would not be caught here.
- Study notes: all tables are static `uint16_t` coefficient dumps with comments documenting taps/phases/ratio/sharpness/quantization, so this is a good reference for scaler kernel families rather than control flow.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_scl_filters_old.c`
- Purpose: currently just a preserved source stub with license/header only.
- Dependencies/integration: none visible beyond the file’s existence in the tree.
- Risks/study notes: no code, declarations, or data are present in this subset, so it contributes no behavior here; its presence suggests an older filter implementation was removed or moved elsewhere.
