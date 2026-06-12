# Chunk Research: chunk_7f2a43fcbddb_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`  
Line range: 2553-5079

## Scope

This chunk is a generated-style register bitfield header fragment for AMD DCN 2.0.1 display hardware. It contains only preprocessor constants, not C functions or data objects. The exported API surface is the macro namespace itself: every visible `#define` maps one hardware register field to a bit shift (`__SHIFT`) or bit mask (`_MASK`).

The chunk begins in the middle of the `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` mask definitions and ends in the middle of the `CM0_CM_BLNDGAM_RAMB_REGION_16_17` block. That means both boundary register groups are incomplete inside this chunk and must be reconciled with adjacent chunks before per-file synthesis.

## APIs and Macro Families

The main API pattern is:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the raw register mask for the same field.
- Register prefixes encode display-pipe instances and blocks, for example `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, `HUBP3`, `HUBPREQ3`, `CURSOR0_3`, `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, and `CM0`.

Visible register families include:

- `HUBP2_*` lines 2553-2633: hub pipe 2 control, clock gating/status, debug, and measurement window fields. The first three lines are trailing masks for request-size chroma configuration from the prior chunk.
- `HUBPREQ2_*` lines 2635-2970: hub request 2 surface pitch, primary/secondary surface and meta addresses, DCC/TMZ surface control, flip control and interrupts, in-use/earliest-in-use tracking, TTU/QoS timing, blank/destination/prefetch/vblank/flip/nominal delivery parameters, cursor timing, and memory power controls/status.
- `HUBPRET2_*` lines 2972-3077: hub return 2 control, memory power, read-line controls/values/status, and interrupt flags.
- `CURSOR0_2_*` lines 3079-3189: cursor block 0 on instance 2, including cursor enable/type, addresses, size/position/hotspot, stereo, memory power, and display metadata (`DMDATA`) registers.
- `HUBP3_*`, `HUBPREQ3_*`, `HUBPRET3_*`, and `CURSOR0_3_*` lines 3191-3930: a homologous set for hub pipe/request/return/cursor instance 3, with additional `HUBP3_DCSURF_*` surface configuration, address configuration, tiling, and viewport start/dimension fields at the start of the instance.
- `DPP_TOP0_*` lines 3931-3996: display pipe processor top-level control, soft reset, CRC value/control, and host read control fields.
- `CNVC_CFG0_*` and `CNVC_CUR0_*` lines 3998-4100: converter configuration, pixel format, fixed-point conversion biases/scales, color keying, 2-bit alpha LUT, and cursor color/control fields.
- `DSCL0_*` lines 4102-4337: scaler coefficient RAM, scaler mode/taps/init/ratio, manual replication, black offset, update/autocal, overscan, output timing, recout/MPC sizes, line buffer format/memory status, output buffer control, and memory power fields.
- `CM0_*` lines 4339-5079: color management controls including input color-space conversion matrices, gamut remap matrices, biases, degamma LUT/register RAM A/B definitions, and blend gamma LUT/register RAM A/B definitions.

The chunk also contains `// addressBlock:` comments that group register prefixes by hardware register block, such as `dce_dc_dcbubp2_dispdec_hubpreq_dispdec`, `dce_dc_dcbubp3_dispdec_cursor0_dispdec`, `dce_dc_dpp0_dispdec_dscl_dispdec`, and `dce_dc_dpp0_dispdec_cm_dispdec`. These comments are important source-map hints for matching fields to offset headers and generated register tables.

## Control Flow

There is no executable control flow in this chunk. Compile-time flow is purely macro expansion:

1. A DCN implementation header or source includes this mask header alongside a matching offset header.
2. Register-table macros such as `TF_SF(...)`, `HUBP_SF(...)`, or similar AMD display helpers refer to register and field names.
3. The preprocessor resolves those names to shift/mask constants.
4. Runtime register helpers use the constants to pack, unpack, set, or test bitfields in MMIO registers.

The semantic runtime flows represented by the fields are nevertheless visible:

- Hub pipe/request programming flows configure surface addresses, tiling, viewport, pitch, DCC/TMZ, request sizing, and TTU/QoS timing before scanout.
- Flip-related fields expose lock, flip type, pending, stereo, interrupt, and status/clear bits that must be sequenced with vblank and surface-update logic.
- Memory-power fields expose disable/force/shutdown/light-sleep controls and status readbacks for hub request/return, cursor, scaler, and output buffer memories.
- Scaler and color-management fields support staged programming of coefficient RAMs, LUT indices/data, region start/end/slope/segment definitions, and matrix remap coefficients.

## State

The macros name hardware state rather than storing software state. Major state categories visible in this chunk:

- Enable/disable and gating state: `HUBP_DISABLE`, `HUBP_CLOCK_ENABLE`, DPP clock/gate controls, scaler/output-buffer memory power controls.
- Status and clear state: underflow, timeout, no-outstanding-request, flip pending/interrupt, memory power status, read-line status, DMDATA status, CRC status/control.
- Surface state: primary/secondary surface addresses, meta-surface addresses, pitch, DCC indicators, TMZ bits, in-use and earliest-in-use addresses.
- Timing/QoS state: TTU watermarks, global/surface/cursor TTU controls, vblank parameters, destination dimensions, per-line delivery, reference-to-pixel frequency, and prefetch settings.
- Cursor and metadata state: cursor mode, color, size, position, hotspot, stereo selection, surface address, and display metadata address/QoS/software write fields.
- Pixel-processing state: converter pixel format, color keyer, scaler coefficient RAM and ratios, line-buffer configuration, gamut remap/input CSC matrices, degamma and blend-gamma LUT/RAM region controls.

Because many fields have paired luma/chroma suffixes (`_C`) and primary/secondary variants, consumers must preserve the exact suffix semantics when deriving register field tables.

## Dependencies and Integration

This header fragment depends on matching register offset definitions elsewhere in the ASIC register tree; the masks alone do not identify MMIO addresses. Examples found outside this chunk include offset macros for the same register names in DCN offset headers, such as `mmHUBP2_DCHUBP_CNTL`, `mmHUBPREQ2_DCSURF_SURFACE_PITCH`, `mmDPP_TOP0_DPP_CONTROL`, and `mmCM0_CM_DGAM_RAMA_REGION_0_1`.

The chunk is consumed by AMD display code through generated register-field table macros. Repository search shows `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c` includes `dcn/dcn_2_0_1_sh_mask.h`, and DPP headers use fields from this namespace in `TF_SF(...)` lists, for example `DPP_TOP0_DPP_CONTROL`, `DSCL0_*`, and `CM0_CM_DGAM_RAMA_REGION_0_1` fields. The integration contract is name-based, so renaming a macro or changing a suffix would break compile-time table construction.

The numbered pipe families are structurally parallel. Instance `2` and instance `3` hub/request/return/cursor blocks share many field names with only the numeric prefix changed. This allows higher-level display code to use common register programming templates per pipe, but it also makes copy/paste or generation errors hard to detect by visual review.

## Risks

- Boundary incompleteness: line 2553 starts with trailing `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` masks whose shifts are in the prior chunk; line 5079 stops before all masks for `CM0_CM_BLNDGAM_RAMB_REGION_16_17` and later region blocks.
- Generated constant drift: a single incorrect mask or shift silently changes MMIO bit packing. The compiler will not detect mismatches if the macro name still exists.
- Instance skew: `HUBP2/HUBPREQ2/HUBPRET2/CURSOR0_2` and `HUBP3/HUBPREQ3/HUBPRET3/CURSOR0_3` blocks are mostly homologous. Differences may be intentional hardware differences or generation errors and require comparison with ASIC specifications or adjacent generated headers.
- Reserved-bit writes: masks define exact writable/readable bit ranges. Runtime helpers that compose values without these masks could corrupt reserved bits; helpers using these masks are safer but still depend on correct constants.
- Status/clear semantics: interrupt and status fields in flip, DMDATA, read-line, timeout, and underflow registers often have write-one-to-clear or sticky behavior. This chunk only exposes bit positions, not behavior, so consumer code must know register semantics elsewhere.
- LUT/region programming risk: degamma and blend-gamma RAM A/B region fields use repeated offset/segment patterns. Partial programming or wrong region ordering can alter color pipeline behavior even if every field write is syntactically correct.

## Unresolved Cross-Chunk References

- Prior chunk must provide the start of `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C`, including its `__SHIFT` definitions and earlier masks for `SWATH_HEIGHT_C`, `PTE_ROW_HEIGHT_LINEAR_C`, `CHUNK_SIZE_C`, `MIN_CHUNK_SIZE_C`, and `META_CHUNK_SIZE_C`.
- Following chunk must complete `CM0_CM_BLNDGAM_RAMB_REGION_16_17` masks and continue the remaining blend-gamma RAM B region definitions.
- Whole-file synthesis should verify that every `__SHIFT` has a corresponding `_MASK` for the same `<REGISTER>__<FIELD>` pair, accounting for the two partial boundary groups.
- Whole-file synthesis should cross-link this mask header with the matching DCN 2.0.1 offset header and the consumer register-field table definitions for `dcn201` display code.
