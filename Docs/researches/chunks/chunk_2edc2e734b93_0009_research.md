# Chunk Research: chunk_2edc2e734b93_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 19838-22344

## Scope

This chunk is a slice of the generated DCN 3.0.0 register shift/mask header. It contains comments and preprocessor constants only; there are no functions, types, storage definitions, loops, conditionals, or executable statements.

The visible range contributes 2,114 `#define` lines: 1,058 field `__SHIFT` macros and 1,056 complete field `_MASK` macros. The imbalance is because the chunk ends in the middle of `CM3_CM_GAMCOR_RAMB_REGION_20_21`, after two `__SHIFT` macros and before the remaining shifts and masks for that register.

## APIs And Data Defined

The exported API surface is a generated macro catalog for MMIO register bitfields. Each complete field normally has:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing/extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field, usually a 32-bit hex literal with an `L` suffix.

Major macro groups visible in this chunk:

- Tail of the `CM2` color-management block: `CM2_CM_GAMCOR_RAMA_REGION_2_3` through `CM2_CM_GAMCOR_RAMB_REGION_32_33`, blend gamma (`CM2_CM_BLNDGAM_*`) controls/LUTs/RAM A/B programming, HDR multiplier, memory power controls/status, dealpha/coefficient format, shaper controls/LUT/RAM A/B programming, 3D LUT mode/index/data/read-write/output normalization/output offsets, and CM2 test/debug index/data fields.
- `DC_PERFMON14_*`: performance counter controls, counter-state select/enables, perfmon controls, interrupt/mask/status fields, and low/high/value fields for the DPP2 performance monitor address block.
- `DPP_TOP3_*`: DPP3 clock/gating/test controls, soft reset fields, CRC values/control fields, and host-read control.
- `CNVC_CFG3_*`: surface pixel format, format-control fields, floating-point conversion bias/scale, color-keyer control and component values, alpha 2-bit LUT, pre-dealpha, pre-CSC mode/matrix coefficients including B coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR3_*`: cursor0 enable/mode, 2x magnification, pitch, line-per-chunk, color values, and cursor FP scale/bias.
- `DSCL3_*`: scaler coefficient RAM tap select/data, mode, tap control, 2-tap/manual replicate controls, horizontal/vertical filter ratios and init values for luma/chroma, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory/status, DSCL memory power control/status, and output-buffer control/memory power.
- Start of the `CM3` color-management block: CM3 control, post-CSC matrices, gamut-remap matrices, bias fields, gamma-correction control/LUT/RAM A programming, and gamma-correction RAM B programming through the first two fields of `CM3_CM_GAMCOR_RAMB_REGION_20_21`.

The chunk includes address-block comments for `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, `dce_dc_dpp3_dispdec_dpp_top_dispdec`, `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`, `dce_dc_dpp3_dispdec_dscl_dispdec`, and `dce_dc_dpp3_dispdec_cm_dispdec`.

## Control Flow

There is no local control flow. Runtime behavior appears only in downstream code that includes this header and uses these constants to compose, mask, or decode MMIO register values.

Typical consuming paths combine these field macros with register offsets from the matching DCN 3.0.0 offset header, then issue register reads/writes through AMDGPU display register helpers. Control flow for color programming, LUT loading, scaler setup, cursor setup, memory power transitions, CRC/debug handling, and performance counter configuration lives outside this generated header.

## State And Data Effects

The macros are compile-time constants and do not allocate memory or mutate software state. Their practical state effect is indirect: any caller that writes hardware registers using these constants can change display pipeline state.

Hardware state represented by this range includes:

- Color pipeline state for DPP2/CM2 and DPP3/CM3: gamma correction, blend gamma, shaper, post-CSC, gamut remap, 3D LUT, bias/dealpha/re-alpha, and LUT RAM addressing/data/control.
- Scaler and line-buffer state for `DSCL3`: taps, ratios, init phases, overscan, recout/MPC geometry, black color, line-buffer data format, memory power, and output-buffer power/control.
- Cursor and converter state for DPP3: cursor format/color/FP scale/bias, surface format, color keying, FP conversion, pre-CSC, and alpha LUT fields.
- Diagnostics and measurement state: DPP3 CRC controls/values, CM2 test/debug registers, and `DC_PERFMON14` counter selection/state/value/interrupt fields.
- Memory power and clock/reset state for CM2, DSCL3, OBUF, and DPP_TOP3.

Correctness depends on every shift and mask matching the DCN 3.0.0 hardware specification and the matching register offsets.

## Dependencies

- This file is protected by the DCN 3.0.0 sh/mask include guard declared earlier in the same header.
- These macros are coupled to `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, which supplies matching `mm...` register offsets and base-index constants for names such as `CM2_CM_BLNDGAM_CONTROL`, `DC_PERFMON14_PERFCOUNTER_CNTL`, `DPP_TOP3_DPP_CONTROL`, `DSCL3_DSCL_MEM_PWR_CTRL`, and `CM3_CM_GAMCOR_CONTROL`.
- Downstream AMD display code normally consumes generated offset and mask headers through register-list macros and helper layers rather than manually spelling every macro at each call site.
- The repeated naming pattern is shared with neighboring generated ASIC headers under `include/asic_reg/dcn/`; cross-generation code can look mechanically similar while still depending on generation-specific bit positions.

## Risks And Invariants

- The line range is not a complete semantic unit. It starts cleanly at `CM2_CM_GAMCOR_RAMA_REGION_2_3`, but the immediately previous register `CM2_CM_GAMCOR_RAMA_REGION_0_1` is outside the chunk. It ends mid-register at `CM3_CM_GAMCOR_RAMB_REGION_20_21`, with the remaining fields and masks on lines 22345-22350.
- Shift/mask pair consistency is the primary invariant. A wrong shift or mask silently corrupts bitfield packing/extraction and may program unrelated hardware bits.
- Instance numbering matters. This range mixes `CM2`, `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3` blocks; a copied field from another instance or ASIC generation can target the wrong display pipeline component.
- LUT/RAM programming fields are order-sensitive in consumers. Index/data/control macros do not encode required sequencing, busy/ack behavior, or access type.
- Status, interrupt, reset, clock-gating, and memory-power fields are hardware-sensitive. Incorrect masks can cause missed interrupts, stuck power transitions, failed LUT programming, display corruption, or diagnostics reporting the wrong state.
- The constants look generated. Manual edits are high risk unless regenerated from the authoritative register database and checked against matching offset/default headers.

## Unresolved Cross-Chunk References

- `CM2_CM_GAMCOR_RAMA_REGION_0_1` appears immediately before this chunk and is needed for the complete CM2 gamma-correction RAM A region table.
- The rest of `CM3_CM_GAMCOR_RAMB_REGION_20_21` and later `CM3_CM_GAMCOR_RAMB_REGION_*` entries continue after this range.
- The complete file-level include guard, copyright, earlier DCN blocks, later DCN blocks, and final `#endif` are outside the requested slice.
- The authoritative hardware register database or generator that produced these masks is not visible in this chunk.
- Consumer code that maps these constants into real register reads/writes is outside the requested line range; full behavioral validation requires the relevant display code and `dcn_3_0_0_offset.h`.
