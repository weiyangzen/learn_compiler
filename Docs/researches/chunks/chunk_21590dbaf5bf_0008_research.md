# Chunk Research: chunk_21590dbaf5bf_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`

Line range: 17416-19939

## Scope

This chunk is part of the generated DCN 3.0.1 register shift/mask header for AMD display hardware. It contains preprocessor constants only: each register field is exported as a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, inline helpers, or runtime branches in this range.

The chunk begins in the tail of the DPP2 `CNVC_CFG2_PRE_REALPHA` definitions, covers several complete DPP2 address blocks, then starts the corresponding DPP3 blocks and ends partway through `CM3` post-CSC B-matrix definitions. The surrounding header guard and licensing are outside this range.

## Exported API Surface

The public API is the macro namespace consumed by DCN301 display code and generic DPP helpers:

- `CNVC_CUR2_*` and `CNVC_CUR3_*`: cursor enable, expansion, pixel inversion, ROM enable, cursor mode, pixel alpha modulation, update-pending status, cursor color entries, and floating-point cursor scale/bias fields.
- `DSCL2_*` and `DSCL3_*`: display scaler fields for coefficient RAM tap selection/data, scaler mode, tap counts, boundary and 2-tap control, manual replication, horizontal/vertical scale ratios and init phases, black color, update/autocal state, overscan, OTG blanking windows, recout/MPC size, line-buffer format/memory partitioning, vertical counters, DSCL memory power state/control, OBUF control, and OBUF memory power state/control.
- `CM2_*`: a large color-management field set for post-CSC, gamut remap, bias, gamma correction, blend gamma, shaper LUT, 3D LUT, memory power, dealpha, coefficient format, HDR multiplier, and test/debug registers.
- `DC_PERFMON12_*`: DPP2 display performance monitor counter control, counter state, monitor control, current value/misc, and low/high counter value fields.
- `DPP_TOP3_*`: DPP3 top-level control, soft reset, CRC values/control, and host read control fields.
- `CNVC_CFG3_*`: DPP3 converter configuration for surface pixel format, format control, floating-point conversion bias/scale, color keyer ranges, alpha 2-bit LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CM3_*`: starts DPP3 color-management definitions with CM bypass/update-pending and post-CSC control/matrix fields. This chunk stops at `CM3_CM_POST_CSC_B_C13_C14`; the rest of the `CM3` block continues in a later chunk.

These macros are token-level constants. Consumers generally use higher-level macro lists such as `DPP_REG_LIST_SH_MASK_DCN30(__SHIFT)` and `DPP_REG_LIST_SH_MASK_DCN30(_MASK)` from `display/dc/dpp/dcn30/dcn30_dpp.h`, instantiated in `display/dc/resource/dcn301/dcn301_resource.c` as `tf_shift` and `tf_mask`.

## Control Flow

There is no executable control flow in this chunk. Build-time control flow is limited to C preprocessor substitution:

1. Register list macros in DPP/resource code name a register and field.
2. Token-pasting helper macros expand those names into `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`.
3. The constants from this header populate shift/mask structs used by runtime register programming code.

Runtime sequencing, such as scaler programming, color LUT programming, cursor update, memory power control, and perf counter setup, is implemented in display driver source files outside this generated header.

## State Model

The chunk models hardware register state as bitfield metadata:

- For each field, `__SHIFT` gives the bit offset and `_MASK` gives the bit mask within a hardware register.
- Many fields are explicit state or latch indicators, including `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, memory `*_PWR_STATE`, perf counter state selectors, and active/interrupt bits.
- Memory power definitions are split by function: CM GAMCOR/BLNDGAM/HDR3DLUT/SHAPER, DSCL LUT/LB groups, and DSCL OBUF.
- DPP2 and DPP3 definitions are mostly repeated per hardware instance. The shared DPP mask structs usually use instance-0 field names, while this file provides instance-specific macro symbols for all instances.

Because this is a generated hardware contract, the constants are effectively immutable ABI-like data for the DCN 3.0.1 register layout.

## Dependencies and Consumers

Direct dependencies are minimal: this header only needs the C preprocessor and its own include guard. It does not include other headers in this range.

Important consumers visible in the repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`, which includes `dcn/dcn_3_0_1_sh_mask.h` and uses the mask/shift macro lists to initialize DCN301 resource structures.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`, which includes the same header for DMUB common register field masks/shifts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h`, which defines the DPP register and mask-list macros for CNVC, DSCL, CM, and DPP_TOP fields that correspond to many names in this chunk.
- Matching address macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`; the mask/shift constants here are only meaningful when paired with those register offsets.

## Risks

- Manual edits are high risk. A single wrong mask or shift silently corrupts hardware register programming for scaling, cursor composition, color conversion, gamma/LUT programming, clock gating, reset, CRC, or performance monitoring.
- The chunk boundaries split logical blocks. Line 17416 starts after the `CNVC_CFG2_PRE_REALPHA` block has already begun, and line 19939 ends before the full `CM3` color-management block is complete.
- Register names are instance-specific, but some consumers use shared instance-0 token names for field layouts. Any generated mismatch between instances could break token-pasted macro expansion or cause incorrect assumptions that all instances share identical bit layouts.
- Repeated LUT region definitions are large and patterned; off-by-one errors in region-pair names or region field masks would be difficult to detect by ordinary compilation if the macro name still exists.
- Several state/control fields are adjacent high-bit masks, such as perf counter control and format crossbar fields. Incorrect masks could clobber unrelated fields in read-modify-write sequences.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier `CNVC_CFG2` converter configuration definitions and the start of `CNVC_CFG2_PRE_REALPHA`; this chunk only includes its final mask line before switching to `CNVC_CUR2`.
- DPP0/DPP1 equivalents for the same CNVC/DSCL/CM macro families are outside this chunk and are needed to compare instance layout consistency.
- The `CM3` block continues after line 19939 with the rest of post-CSC B-matrix, gamut remap, gamma, LUT, shaper, 3D LUT, memory power, and debug fields.
- Runtime behavior for the fields is unresolved here and must be read from DPP implementation files, especially DCN30 DPP/scaler/color-management code and DCN301 resource initialization.
- Semantic meanings of enumerated field values, such as scaler modes, color matrix modes, LUT config modes, memory power states, and perf counter selectors, are not defined in this header; they must come from hardware documentation or driver-side enums/helpers.
