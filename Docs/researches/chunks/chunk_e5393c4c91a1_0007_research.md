# Chunk Research: chunk_e5393c4c91a1_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 14934-17446

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header segment. It contains 2,114 `#define` constants for bit-field shifts and masks, plus register-group comments and address-block markers. There are no function bodies, structs, runtime branches, or storage definitions in this range.

The range begins in the final mask macro for `CM0_CM_BLNDGAM_RAMA_REGION_18_19`, then covers the tail of DPP0 color-management masks, DPP0 top/perfmon masks, DPP1 converter/scaler masks, and a large portion of DPP1 color-management masks. It ends after the three shift macros of `CM1_CM_COEF_FORMAT`; that register's mask macros continue immediately after this chunk.

## APIs And Data Contract

The public API is preprocessor symbols consumed by AMD display driver register-access helpers. Each field is represented by a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset used to shift raw field values into or out of a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to preserve or isolate the same field.

The visible macro namespaces and register blocks are:

- `CM0_CM_BLNDGAM_*`: end of DPP0 blend-gamma RAM A region layout and all RAM B start/end/offset/region layout fields.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_MEM_PWR_*`, `CM0_CM_DEALPHA`, `CM0_CM_COEF_FORMAT`, `CM0_CM_SHAPER_*`, `CM0_CM_3DLUT_*`, and `CM0_CM_TEST_DEBUG_*`: DPP0 color-management multiplier, memory power, dealpha, coefficient-format, shaper LUT/RAM, 3D LUT, and debug fields.
- `DPP_TOP0_*`: DPP0 top-level clock gate, soft reset, CRC, and host-read-control fields.
- `DC_PERFMON11_*`: DPP0 perfmon counter control/state/value fields.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: DPP1 format converter, pre-CSC, color keyer, alpha LUT, pre-dealpha/degamma/realpha, and cursor fields.
- `DSCL1_*`: DPP1 scaler coefficient RAM, scaler mode/taps, recout/MPC sizing, overscan, line-buffer, scaler memory power, OBUF, and timing-related fields.
- `CM1_CM_*`: DPP1 color-management control, post-CSC, gamut remap, bias, gamcor LUT/RAM A/B, blend-gamma LUT/RAM A/B, HDR multiplier, memory power, dealpha, and the start of coefficient-format fields.

The header uses generated naming conventions to tie these masks to corresponding address macros from sibling ASIC register headers. The constants are not useful alone: callers need the matching register address definitions and helper macros/functions that combine address, shift, mask, and value.

## Control Flow

There is no executable control flow in this chunk. Compile-time inclusion is the only local flow: source files that include this header gain these preprocessor constants, and omitted inclusion removes the names from compilation.

Runtime control flow exists in consumers outside this chunk. Typical driver flow is:

1. Choose a DPP instance and register address from a companion register-offset header.
2. Use these `__SHIFT` and `_MASK` macros through AMD register helpers to pack a desired field value.
3. Perform MMIO reads/writes to program DPP color management, scaler, converter, cursor, CRC, perfmon, memory power, or debug hardware.
4. For status fields, read the register and mask/shift the field back into a software value.

Several field names show hardware double-buffering or update semantics even though the actual sequencing is outside this file: `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, `SCL_UPDATE_PENDING`, CRC one-shot pending, and memory-power state fields.

## State And Semantics

The chunk defines immutable compile-time register metadata. It does not allocate state, but it describes mutable hardware state in the DPP register file.

Important visible hardware-state categories include:

- Color LUT/RAM state: `GAMCOR`, `BLNDGAM`, and `SHAPER` use LUT index/data/control registers, RAM A/B region descriptors, start/end values, slopes, bases, offsets, and per-channel fields. Region descriptor macros consistently pack even and odd regions into one 32-bit register: LUT offset at bits `0:8` or `16:24`, segment count at bits `12:14` or `28:30`.
- Color-matrix state: `CM1_CM_POST_CSC_*` and `CM1_CM_GAMUT_REMAP_*` define 16-bit coefficient pairs for main and B coefficient banks, plus current-mode fields.
- Format-converter state: `CNVC_CFG1_FORMAT_CONTROL` controls expansion, 16-bit conversion, alpha enable, bypass, clamping, update pending, and RGB crossbar fields. `CNVC_CFG1_PRE_CSC_*` and `_B_*` mirror the coefficient-pair pattern for pre-CSC banks.
- Scaler state: `DSCL1_SCL_*` defines coefficient RAM tap select/data, mode, tap control, scaling ratios, initial phases, black color, autocal, recout/MPC geometry, line-buffer format/memory, and vertical counters.
- Power/debug state: `CM0_CM_MEM_PWR_CTRL*`, `CM1_CM_MEM_PWR_CTRL`, `DSCL1_DSCL_MEM_PWR_CTRL`, and `DSCL1_OBUF_MEM_PWR_CTRL` expose force/disable/mode bits and matching status/state fields. `CM0_CM_TEST_DEBUG_*` exposes index/write-enable/data fields.
- Top/perfmon state: `DPP_TOP0_DPP_CONTROL` controls DPP clock enables/gates; `DPP_TOP0_DPP_SOFT_RESET` resets CNVC, DSCL, CM, and OBUF; CRC registers expose sampled RGBA CRC values and source/format controls; `DC_PERFMON11_*` defines event selection, run/stop controls, interrupt controls, counter states, and 64-bit value halves.

## Dependencies

This chunk depends on the broader AMD DC register header ecosystem:

- Companion offset/address headers for `dcn_3_1_2` provide the actual MMIO register addresses for the register names used here.
- AMD display driver register helpers, commonly using mask/shift tables or `REG_SET`, `REG_UPDATE`, and related macros, consume these names to write/read fields.
- Hardware generation conventions provide semantic meaning for names like DPP0/DPP1, CM0/CM1, CNVC, DSCL, OBUF, GAMCOR, BLNDGAM, SHAPER, 3DLUT, and PERFMON.
- Adjacent chunks in this same header complete split register groups. This chunk starts after earlier `CM0_CM_BLNDGAM_RAMA_REGION_*` definitions and stops before the masks and following registers after `CM1_CM_COEF_FORMAT`.

No local include directives or preprocessor conditionals are introduced in this range. Any include guards, license text, generator provenance, or conditional compilation are outside the requested lines.

## Risks And Edge Cases

- The chunk boundaries are not semantic boundaries. Line 14934 is only the final mask for `CM0_CM_BLNDGAM_RAMA_REGION_18_19`; the matching shifts and other masks are before the range. Lines 17444-17446 define only `CM1_CM_COEF_FORMAT` shifts; its masks are after the range.
- The macros are generated and highly repetitive. Manual edits risk silent bit-field corruption, especially in RAM region sequences where one off-by-one region number or bank prefix would compile cleanly but program the wrong hardware field.
- Several high-bit masks use signed-looking 32-bit constants with an `L` suffix, such as `0xFFFF0000L`, `0xE0000000L`, and `0x80000000L`. Consumers must treat them as bit masks with appropriate unsigned register types to avoid sign-extension surprises in ad hoc code.
- Field pairs must remain internally consistent. A shift/mask mismatch can cause values to be truncated, overlap other fields, or fail to clear stale bits during read-modify-write sequences.
- Memory power, soft reset, clock gate, LUT write-enable, CRC, perfmon interrupt, and update-pending fields affect hardware sequencing. The header does not encode ordering constraints; caller code must ensure safe programming order, polling, and synchronization.
- DPP instance numbering is mixed across the range: DPP0 top/perfmon appears between DPP0 CM and DPP1 CNVC/DSCL/CM blocks. Any merged documentation should avoid assuming a single DPP instance for the whole chunk.

## Unresolved Cross-Chunk References

- The full `CM0_CM_BLNDGAM_RAMA_REGION_18_19` definition is in the previous chunk.
- `CM0_CM_BLNDGAM_RAMA_REGION_0_1` through `18_19` start before this range; this chunk only completes regions `20_21` through `32_33`.
- The masks for `CM1_CM_COEF_FORMAT` and the following `CM1_CM_SHAPER_*` register definitions continue after line 17446.
- The actual register addresses, any generated register lists, and the C code that programs these fields are outside this chunk.
- Hardware reset values, legal enum values for mode/select fields, and required programming sequences are not present in this generated mask header and must be resolved from other headers, driver code, or hardware documentation.
