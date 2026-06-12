# Chunk Research: chunk_9eb6e721f629_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 47225-49897

## Scope

This chunk is a generated-style AMD DCE 12.0 register field mask header segment. It contains C preprocessor `#define` constants for register bit positions and masks. It has no functions, types, inline helpers, branches, loops, or direct register I/O.

The range starts inside the `DC_COMBOPHYPLLREGS1_OBSERVE1` register definition: the first visible line is only `lock_timer__SHIFT`, while earlier `OBSERVE1` shift fields are above the chunk. It then completes `DC_COMBOPHYPLLREGS1_DFT_OUT`, covers full display PHY/UNIPHY groups for instances 2 and 3, covers the large reserved table for `UNIPHY4`, and ends inside `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` before that register's mask definitions.

Visible address blocks:

- `dce_dc_dcio_uniphy2_dispdec`: `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`.
- `dce_dc_dc_combophycmregs2_dispdec`: common COMBOPHY instance 2 fuse, margin/deemphasis, lane power/reset, calibration, TX control, and RFU fields.
- `dce_dc_dc_combophytxregs2_dispdec`: per-lane TX control, margin/deemphasis, global TX command bus, and TX RFU fields for lanes 0-3.
- `dce_dc_dc_combophypllregs2_dispdec`: PLL frequency, bandwidth, calibration, loop, regulator, observe, and DFT fields.
- `dce_dc_dcio_uniphy3_dispdec`: `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`.
- `dce_dc_dc_combophycmregs3_dispdec`: common COMBOPHY instance 3 fields matching the instance 2 common layout.
- `dce_dc_dc_combophytxregs3_dispdec`: per-lane TX fields for COMBOPHY TX instance 3, lanes 0-3.
- `dce_dc_dc_combophypllregs3_dispdec`: PLL field layout matching the instance 2 PLL block.
- `dce_dc_dcio_uniphy4_dispdec`: `DCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`.
- `dce_dc_dc_combophycmregs4_dispdec`: begins with common fuse fields and partial nominal margin/deemphasis shifts.

## API Surface

The API exported by this chunk is purely macro-based:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the 32-bit field mask, normally with an `L` suffix.

Callers in the display driver can combine these with register read/write helper macros to compose values, extract fields, or validate bit widths. The chunk supplies field metadata only; register addresses, access methods, reset values, and sequencing rules are not defined here.

Key visible macro families:

- `DCIO_UNIPHY{2,3,4}_UNIPHY_MACRO_CNTL_RESERVED{0..159}` each expose one full-width `UNIPHY_MACRO_CNTL_RESERVED` field at shift `0x0` and mask `0xFFFFFFFFL`.
- `DC_COMBOPHYCMREGS{2,3}_COMMON_FUSE1/2/3` expose fuse validity, populated/unpopulated bits, RON/RTT override/control fields, refresh calibration enable, TX FIFO pointer, electrical-idle detect threshold selection, and spare regions.
- `DC_COMBOPHYCMREGS{2,3}_COMMON_MAR_DEEMPH_NOM` defines nominal TX margin and generation-specific deemphasis bytes.
- `DC_COMBOPHYCMREGS{2,3}_COMMON_LANE_PWRMGMT`, `COMMON_TXCNTRL`, `COMMON_LANE_RESETS`, and `COMMON_ZCALCODE_CTRL` define lane power gating, slew/dual-DVI control, active-low lane resets for lanes 0-7, and Z-calibration override controls.
- `DC_COMBOPHYTXREGS{2,3}_CMD_BUS_TX_CONTROL_LANE{0..3}` defines per-lane TX power, power-gating enable, and ready fields.
- `DC_COMBOPHYTXREGS{2,3}_MARGIN_DEEMPH_LANE{0..3}` defines per-lane margin, deemphasis, and margin-enable fields.
- `DC_COMBOPHYTXREGS{2,3}_CMD_BUS_GLOBAL_FOR_TX_LANE{0..3}` defines link-speed, gang-mode, max-link-rate, PCS clock/frequency, PLL always-on, read-clock divide, TX boost, and binary RON-code offset fields.
- `DC_COMBOPHYPLLREGS{2,3}_FREQ_CTRL*`, `BW_CTRL_*`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE*`, and `DFT_OUT` define PLL frequency-control words, divider/SSC controls, loop bandwidth, TDC/KDCO calibration, feedback/phase controls, regulator controls, debug observe selectors, lock timer/status control fields, and DFT output.

## Control Flow

There is no executable software control flow in this chunk.

The implied hardware programming flow is that display PHY setup code uses these macros to program or inspect the DCIO/COMBOPHY/UNIPHY blocks for transmitter instances 2, 3, and part of 4:

1. Common COMBOPHY fields select fused calibration data, power-gating behavior, lane resets, TX control defaults, and Z-calibration overrides.
2. Per-lane TX command-bus fields set lane power state, per-lane margin/deemphasis, global link parameters, PCS clock behavior, boost, and drive-strength offsets.
3. PLL fields define output frequency, fractional-N operation, spread-spectrum enablement, loop/filter behavior, calibration behavior, regulator behavior, debug observation, and DFT data access.
4. UNIPHY reserved macro-control fields represent full 32-bit reserved/control slots whose behavior is not explained by the field names in this header.

Any real read/modify/write sequencing, polling, or synchronization is outside this generated `_sh_mask.h` slice.

## State Represented

The chunk describes packed 32-bit hardware register fields rather than C runtime state. The represented hardware state includes:

- Full-width reserved macro-control words for UNIPHY instances 2, 3, and 4.
- Common COMBOPHY fuse and calibration state, including validity bits, RON/RTT calibration values and controls, TX FIFO pointer fuse data, electrical-idle threshold selection, and spare/unpopulated regions.
- Lane-level state for eight logical common lanes, including active-low resets and power-gating masks/delays.
- Per-transmitter-lane state for four TX lanes per COMBOPHY TX instance, including power state, power gating, ready status, margin/deemphasis settings, link-speed controls, PCS clocking, boost controls, and drive-strength offset.
- PLL state for instances 2 and 3, including frequency-control words, reference/VCO dividers, fractional and SSC enable bits, bandwidth controls, calibration controls, loop/feedback controls, VREG controls, observe/debug selectors, lock timing, and DFT data.

The values are position-sensitive ABI data for AMD display hardware. Prefixes distinguish otherwise repeated layouts across hardware instances; for example, `DC_COMBOPHYPLLREGS2_*` and `DC_COMBOPHYPLLREGS3_*` carry the same field names and masks for different register blocks.

## Dependencies

- This header depends on the generated AMD ASIC register naming convention and on downstream code treating matching `__SHIFT` and `_MASK` macros as a pair.
- It is expected to be paired with the corresponding DCE 12.0 register offset/address header, commonly a sibling such as `dce_12_0_offset.h`; this chunk does not provide register addresses.
- Runtime users are AMDGPU display/DC code paths that program DCE 12.0 DCIO, UNIPHY, COMBOPHY common, COMBOPHY TX, and COMBOPHY PLL registers through register access helpers.
- Hardware semantic dependencies are outside the chunk: field access type, reset value, safe programming order, required delays, polling conditions, and which reserved/RFU bits must be preserved are not encoded in these macros.
- Adjacent generated chunks define the same layouts for earlier/later PHY instances and complete the partially visible boundary registers.

## Risks

- Boundary incompleteness: line 47225 starts after the first four `DC_COMBOPHYPLLREGS1_OBSERVE1` shift definitions, and line 49897 stops before `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` mask definitions. Treating this chunk alone as complete would lose field-pair information at both edges.
- Mask/shift mismatch risk: callers must use the matching prefix, register, and field. The file repeats nearly identical layouts across instances 2, 3, and 4, so copy/paste or automated transformation mistakes can silently target the wrong PHY instance.
- Reserved/RFU field risk: the chunk exposes many full-width reserved or RFU fields. The header gives bit positions but not whether writes are legal, ignored, dangerous, or require preserving readback values.
- Hardware ABI fragility: an incorrect mask or shift can misprogram display PHY, link training, PLL lock, lane reset, or power management behavior without compile-time diagnostics.
- Narrow-field truncation risk: many fields are 1-5 bits wide, while callers often pass plain integers. Correct use requires masking/range validation before shifting.
- Access-semantics ambiguity: fields named `*_rdy`, `*_clkdone`, lock/observe bits, and reset bits may have status, latch, clear, or active-low semantics not visible in this header.

## Unresolved Cross-Chunk References

- Previous lines are needed for the complete `DC_COMBOPHYPLLREGS1_OBSERVE1` definition, including `digobs_sel`, `digobs_trig_sel`, `digobs_div`, and `digobs_trig_div` shifts before this chunk.
- Later lines are needed for the complete `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` masks and the rest of the COMBOPHYCMREGS4 common block.
- Register address macros are outside this `_sh_mask.h` chunk and must be resolved from the matching offset/address header.
- Driver call sites that use these specific macros are outside the chunk; this slice cannot determine which fields are actively used by DCE 12.0 display initialization, link training, or diagnostics.
- Hardware documentation or generated register metadata is needed to resolve reserved/RFU semantics, reset values, legal value ranges, and required write ordering.
