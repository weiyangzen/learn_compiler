# Chunk Research: chunk_d5c4b8c54d38_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 22345-24850

## Scope

This chunk is a generated-style AMD DCN 3.0 register shift/mask header segment. It contains only C preprocessor constants for packed hardware register fields: no functions, structs, variables, executable statements, loops, branches, includes, or local preprocessor conditionals.

The range starts inside the `CM3_CM_GAMCOR_RAMB_REGION_20_21` register field group and ends inside the `CM4_CM_BLNDGAM_RAMA_REGION_32_33` register field group. It contains 2,114 visible `#define` lines and 385 register/address-block comments.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helper code:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and masks for 32-bit DPP/DCN hardware registers. The companion register offsets and indices are not defined in this file; they are expected in the matching DCN 3.0 offset headers and consumed through AMDGPU register access macros such as `REG_SET_FIELD`-style helpers.

Major visible groups:

- Tail of DPP3 color management (`CM3_*`): gamma-correction RAM B region definitions, blend gamma control/LUT/RAM A/RAM B definitions, HDR multiplier, color-management memory power controls/status, dealpha and coefficient format controls, shaper controls/LUT/RAM A/RAM B definitions, 3D LUT controls/data/output normalization and offsets, and CM test debug index/data.
- DPP3 performance monitor address block `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON15_*` counter control, state, monitor control, current-value, high, and low masks.
- DPP4 top address block `dce_dc_dpp4_dispdec_dpp_top_dispdec`: `DPP_TOP4_*` clock/gating control, soft reset, CRC value/control, and host-read throttling fields.
- DPP4 CNVC config address block `dce_dc_dpp4_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG4_*` surface pixel format, format conversion, FP bias/scale, color keying, alpha 2-bit LUT, pre-dealpha, pre-CSC matrices including alternate `B` coefficients, coefficient format, pre-degamma, and pre-realpha.
- DPP4 cursor address block `dce_dc_dpp4_dispdec_cnvc_cur_dispdec`: `CNVC_CUR4_CURSOR0_*` enable/mode/update, two cursor colors, and FP scale/bias fields.
- DPP4 scaler address block `dce_dc_dpp4_dispdec_dscl_dispdec`: `DSCL4_*` coefficient RAM selection/data, scaler mode/taps, scale ratios and filter init values, black color, update/autocal, overscan, blanking, recout/MPC sizing, line-buffer format/memory/vcounter, DSCL/OBUF memory power control and status.
- DPP4 color management address block `dce_dc_dpp4_dispdec_cm_dispdec`: beginning of `CM4_*` CM control, post-CSC matrices, gamut remap matrices, bias, gamma-correction control/LUT/RAM A/RAM B, and blend-gamma control/LUT/RAM A definitions.

## Control Flow

There is no local software control flow. Runtime control flow appears only in code that includes this header and uses the macros while programming display pipeline registers.

The implied consumer flow is:

1. Select a DPP instance/register from the matching offset header.
2. Use a `__SHIFT` and `_MASK` pair from this file to compose or extract a field value.
3. Read/modify/write or read a 32-bit register through AMDGPU display register helpers.
4. Follow hardware-specific sequencing outside this file for LUT programming, memory power transitions, scaler updates, CRC/perfmon capture, or color-pipeline enablement.

The repeated RAM region groups encode table layout rather than loops. For example, `*_REGION_0_1` through `*_REGION_32_33` pack two PWL regions per register, usually with region N at low bits and region N+1 at high bits.

## State And Data Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with constants.

When used by driver code, the fields represent hardware state including:

- Color pipeline modes and current-mode status for gamma correction, blend gamma, shaper, post-CSC, gamut remap, pre-CSC, pre-degamma, and pre/re-alpha controls.
- LUT index/data/control state for gamma correction, blend gamma, shaper, and 3D LUT programming.
- PWL RAM A/B start, slope, base, end, offset, LUT offset, and segment-count fields for color curves.
- Memory power request/status fields for CM, DSCL, and OBUF memories.
- DPP clock gating, dynamic gating, soft reset, CRC capture, host read-rate control, and perfmon counters.
- CNVC format conversion, color keying, alpha LUT, cursor controls, and scaler ratios/filter initialization.

Many fields share a 32-bit register with unrelated fields, so consumers must preserve untouched bits during read-modify-write operations. Full-width masks such as `0xFFFFFFFFL` appear for data/counter fields; high-bit masks such as `0x80000000L` rely on unsigned 32-bit hardware semantics even though the literals use the C `L` suffix.

## Dependencies

This header depends on the matching DCN 3.0 register offset/address headers for actual register addresses and on AMDGPU/DC display helper macros for field insertion and extraction.

Runtime consumers are expected in AMDGPU DCN/DPP code paths that program:

- DPP color management and transfer functions.
- Shaper, gamut, CSC, gamma, blend-gamma, and 3D LUT state.
- CNVC input formatting, cursor color/format conversion, and alpha behavior.
- DSCL scaling, line-buffer, overscan, and memory-power behavior.
- DPP CRC and perfmon capture.

The hardware specification or generated register database remains the source of truth for reset values, legal enum values, access permissions, write-one-to-clear behavior, polling requirements, and ordering constraints. None of those semantics are encoded by these mask/shift definitions.

## Risks And Invariants

- Boundary incompleteness: line 22345 starts after the first two shift definitions for `CM3_CM_GAMCOR_RAMB_REGION_20_21`; line 24850 ends before the mask definitions for `CM4_CM_BLNDGAM_RAMA_REGION_32_33`.
- Generated-header fragility: an incorrect mask or shift still compiles but can silently program the wrong hardware bits.
- Shift/mask pairing is mandatory. Similarly named `CM3` and `CM4` macros, or `GAMCOR`, `BLNDGAM`, and `SHAPER` RAM A/B macros, are easy to mix up.
- Repeated RAM region definitions are positional and patterned. For paired region registers, offsets and segment counts follow a consistent bit layout: low region fields at shifts `0x0` and `0xc`, high region fields at `0x10` and `0x1c`, with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Current/status fields and request/control fields often live in the same generated namespace but may have different access behavior in hardware. The header does not distinguish read-only, write-only, sticky, or write-one-to-clear bits.
- `CM3` and `CM4` blocks appear to mirror DPP instance patterns. Mechanical edits should preserve instance numbering and register family alignment unless checked against the register database.
- Some visible groups are only partial logical subsystems. For example, DPP4 blend-gamma RAM B starts after this chunk, while earlier DPP4 CM setup starts within the chunk.

## Unresolved Cross-Chunk References

- The beginning of `CM3_CM_GAMCOR_RAMB_REGION_20_21` is before this chunk.
- The rest of `CM4_CM_BLNDGAM_RAMA_REGION_32_33` and subsequent `CM4_CM_BLNDGAM_RAMB_*` definitions are after this chunk.
- The matching offset definitions for all visible registers are outside this source range.
- Consumer code that interprets enum values, sequences LUT updates, polls update-pending/current fields, handles memory power state, and programs perfmon/CRC is outside this chunk.
- The generator or hardware register database used to produce these masks is not visible here.
