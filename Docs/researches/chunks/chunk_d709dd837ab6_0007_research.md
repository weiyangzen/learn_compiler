# Chunk Research: chunk_d709dd837ab6_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 14853-17362

## Scope

This chunk is part of the generated DCN 3.0.2 shift/mask header guarded by `_dcn_3_0_2_SH_MASK_HEADER`. It contains preprocessor constants only: no C functions, structs, enums, branches, storage, or executable statements.

The range starts inside the `CM0_CM_BLNDGAM_RAMA_REGION_6_7` field list. Lines 14853-14855 contain only the trailing mask definitions for region 6/7; the register comment and shift definitions are before this chunk. The range ends inside `CM1_CM_BLNDGAM_RAMB_REGION_24_25`: line 17362 defines the region 25 LUT-offset mask, while the region 25 segment-count mask and later blend-gamma RAMB regions continue after this chunk.

The visible content is organized by generated `// addressBlock:` comments and register comments. It covers the tail of DPP0 color-management blend-gamma RAM A, the rest of DPP0 color-management blend-gamma RAM B, DPP0 shaper and 3DLUT fields, DPP0 perfmon block 11, and a large DPP1 section spanning top control, converter/cursor, scaler, and color-management fields.

## APIs And Data Defined

The public API of this chunk is 2,114 `#define` lines with generated names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants encode bit positions and bit masks for AMD display register helpers. Consumers combine them with matching register-offset headers and field-list macros, then use register helper code to compose MMIO values.

Major visible register groups:

- `CM0_CM_BLNDGAM_RAMA_REGION_*`: tail of blend-gamma RAM A region packing for DPP0, covering regions 6/7 masks and complete region pairs 8/9 through 32/33. Each pair packs LUT offset and segment-count fields for two adjacent regions.
- `CM0_CM_BLNDGAM_RAMB_*`: DPP0 blend-gamma RAM B start/end/base/slope/offset fields for B, G, and R channels, plus region pairs 0/1 through 32/33.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_MEM_PWR_CTRL`, `CM0_CM_MEM_PWR_STATUS`, `CM0_CM_DEALPHA`, and `CM0_CM_COEF_FORMAT`: DPP0 color-management HDR multiplier, memory power control/status, dealpha enable, and coefficient-format fields.
- `CM0_CM_SHAPER_*`: DPP0 shaper control, channel offsets/scales, LUT index/data/write enable, RAM A and RAM B start/end/region descriptors for regions 0/1 through 32/33.
- `CM0_CM_MEM_PWR_CTRL2`, `CM0_CM_MEM_PWR_STATUS2`, `CM0_CM_3DLUT_*`, and `CM0_CM_TEST_DEBUG_*`: DPP0 shaper and HDR 3DLUT memory power fields, 3DLUT mode/index/data/read-write/output normalization/output offset fields, and color-management test debug index/data fields.
- `DC_PERFMON11_*`: performance counter and performance monitor control/status/data fields, including event selection, counted-value type, counter state selectors, run/clock controls, count-off interrupt controls, interrupt status/ack bits, counter low/high readback, and count-value low fields.
- `DPP_TOP1_*`: DPP1 top-level control, soft reset, CRC values/control, and host-read control fields.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: DPP1 converter and cursor fields for surface pixel format, format control, floating-point conversion bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, pre-realpha, cursor mode/colors, and cursor FP scale/bias.
- `DSCL1_*`: DPP1 scaler fields for coefficient RAM tap selection/data, scaler mode, tap control, DSCL control, 2-tap control, manual replication, horizontal/vertical luma/chroma scale ratios and initial phases, black color, update/autocal, extended overscan, OTG blanking, recout/MPC size, line-buffer format/memory, memory power, output buffer, and memory power state.
- `CM1_CM_*`: DPP1 color-management fields for bypass/update status, post-CSC and gamut-remap matrices for A/B banks, bias, gamma correction control/LUT/RAM A/RAM B, and blend-gamma control/LUT/RAM A/RAM B through the truncated `CM1_CM_BLNDGAM_RAMB_REGION_24_25` group.

The repeated region descriptors follow a consistent layout: lower region `LUT_OFFSET` at shift `0x0` with mask `0x000001FFL`, lower region `NUM_SEGMENTS` at shift `0xc` with mask `0x00007000L`, upper region `LUT_OFFSET` at shift `0x10` with mask `0x01FF0000L`, and upper region `NUM_SEGMENTS` at shift `0x1c` with mask `0x70000000L`. Start/end/base/slope/offset fields use narrower channel-specific masks such as `0x0003FFFFL`, `0x0007FFFFL`, `0x0000FFFFL`, `0x3FFF0000L`, or `0xFFFF0000L` depending on the register.

## Control Flow

There is no local control flow. The file contributes constants to the C preprocessor; any runtime behavior is in consumers.

For DCN 3.0.2, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header together with `dcn_3_0_2_offset.h`. That resource layer instantiates DCN 3.0-era display blocks and register tables. Shared DPP, IPP/CNVC, scaler, color-management, perfmon, and resource code then uses token-pasted register and field names through macros such as `SRI`, `SRI_ARR`, `SF`, `IPP_SF`, and related generation-specific field-list macros.

At runtime, helper APIs such as `REG_SET`, `REG_UPDATE`, `REG_UPDATE_N`, `REG_GET`, and generated mask/shift tables use these constants to place values into fields and extract field values from MMIO reads. This chunk does not sequence hardware programming, poll update-pending bits, serialize LUT writes, validate matrix or LUT data, or acknowledge interrupts by itself.

## State And Data Effects

This chunk defines no mutable software state and has no direct side effects. It allocates no memory, exports no linker symbols, performs no MMIO, and cannot change hardware state on its own.

When consumed by register programming code, the constants indirectly affect:

- DPP0 color-management state: blend-gamma RAM A/B PWL region layout, shaper RAM A/B PWL region layout, HDR multiplier, dealpha, coefficient format, shaper LUT contents, 3DLUT mode/data/output normalization, and CM debug access.
- DPP0 color-management memory state: power force/disable/status fields for gamma-correction, blend-gamma, shaper, and HDR 3DLUT memories.
- DPP0 perfmon state: event selection, counter run/stop behavior, counted-value selection, interrupt enable/status/acknowledge fields, and counter readback packing for `DC_PERFMON11`.
- DPP1 front-end state: top-level enable/control/soft-reset/CRC/host-read behavior.
- DPP1 converter/cursor state: source pixel format, alpha expansion, FP conversion scale/bias, color keying, pre-dealpha/pre-realpha, pre-CSC matrix selection and coefficients, cursor enable/mode/colors, and cursor FP scale/bias.
- DPP1 scaler state: scaler mode, taps, coefficient RAM access, scale ratios, initial phases, overscan, recout/MPC dimensions, line-buffer memory partitioning, update/autocal state, and output-buffer behavior.
- DPP1 color-management state: post-CSC and gamut-remap matrices, bias, gamma correction LUT/PWL RAMs, blend-gamma LUT/PWL RAMs, and associated RAM region metadata.

Downstream callers must ensure runtime values fit the masks and obey hardware sequencing rules. This header does not distinguish writable, read-only, status, write-one-to-clear, double-buffered, or latch-on-update behavior beyond names such as `*_STATUS`, `*_ACK`, `*_CURRENT`, and `*_UPDATE_PENDING`.

## Dependencies

Local dependencies are limited to C preprocessor semantics and the surrounding include guard. The chunk has no local `#include` directives.

External dependencies visible from the repository:

- `dcn302_resource.c` includes this header directly for DCN 3.0.2 ASIC support.
- The matching register address header, `dcn_3_0_2_offset.h`, supplies MMIO register addresses and base indices. This shift/mask header supplies field encodings only; both are needed for usable register access.
- Shared AMD display register helpers and field-list macros depend on exact generated token names. Renaming or removing a macro breaks token-pasted table construction at compile time.
- Runtime users are outside this chunk and include shared DCN DPP/color/scaler/converter/perfmon paths. The file names and type abstractions are not repeated in this generated range, so the report infers use from the included header and naming conventions.
- Similar logical registers exist in sibling generation headers such as DCN 3.0.0 and DCE 12.0, but bit layouts can differ. This chunk is specifically the DCN 3.0.2 contract.

## Risks And Invariants

- This is generated hardware-description data. Manual edits can desynchronize DCN 3.0.2 software from the ASIC register database and the sibling offset header.
- The macro namespace is flat. Wrong prefixes, duplicate names, or missing macros can break broad display-driver builds or bind a field-list macro to an unintended definition.
- Shift and mask constants must remain paired. A correct field name with an incorrect mask or shift can silently overwrite adjacent hardware fields.
- Region descriptor families are highly repetitive and copy/generator errors are easy to miss. The chunk contains many pairs across `BLNDGAM_RAMA`, `BLNDGAM_RAMB`, `SHAPER_RAMA`, `SHAPER_RAMB`, `GAMCOR_RAMA`, `GAMCOR_RAMB`, and `BLNDGAM_RAMA/RAMB`.
- Some field names contain the word `MASK` as part of the hardware field, for example `*_WRITE_EN_MASK` and `PERFCOUNTER_OFF_MASK`. Tools that classify macros by suffix alone must handle names such as `*_WRITE_EN_MASK__SHIFT` and `*_WRITE_EN_MASK_MASK`.
- Status and acknowledge fields appear in perfmon, update, CRC, memory-power, and mode-current groups. The clear or latch semantics are not specified by this chunk and must be checked in programming code or hardware documentation.
- Memory-power fields for CM and DSCL affect LUTs, line buffers, output buffers, and 3DLUT memories. Programming them out of sequence can plausibly corrupt display output or block later LUT/scaler writes.
- Matrix/LUT/color-key/shaper/gamma fields are packed fixed-point hardware fields. This chunk only exposes bit widths; signedness, scaling, clamping, and bank-switching rules are cross-chunk/runtime concerns.
- DPP0 and DPP1 prefixes indicate instance-specific register blocks. Consumers must use matching instance tables and offsets rather than assuming DPP0 and DPP1 addresses are interchangeable.
- The chunk begins and ends mid-register group, so a verifier looking only at this range will see incomplete macro pairs at both boundaries.

## Unresolved Cross-Chunk References

- The `CM0_CM_BLNDGAM_RAMA_REGION_6_7` comment and shift definitions, plus the first mask for region 6 LUT offset, are before line 14853.
- The rest of `CM1_CM_BLNDGAM_RAMB_REGION_24_25`, including `CM1_CM_BLNDGAM_RAMB_EXP_REGION25_NUM_SEGMENTS_MASK`, is after line 17362.
- Later `CM1_CM_BLNDGAM_RAMB_REGION_*` pairs beyond 24/25 continue after this chunk.
- The register offset/base-index definitions for all visible registers are in `dcn_3_0_2_offset.h`, outside the requested source range.
- The field-list macros and register-access functions that consume these constants are outside this generated header.
- Hardware programming order for shaper/gamma/blend LUT banks, 3DLUT host/DMA writes, scaler update sequencing, perfmon interrupt acknowledgement, and memory-power transitions is not encoded in this chunk.
