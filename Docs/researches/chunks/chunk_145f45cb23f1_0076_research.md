# Chunk Research: chunk_145f45cb23f1_0076

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 183188-185582

## Scope

This chunk is a generated-style slice of the DCN 3.2.0 shift/mask header for the `C20_PHY_CR3_LANEX_DIG` register namespace. It defines preprocessor constants only: bit shifts and bit masks for lane digital, TX, RX, adaptation, status, and analog transfer registers. There are no functions, structs, enums, storage objects, conditionals, includes, or executable statements in this range.

The visible range contains 2,169 `#define` lines and 226 register-block comment markers. Most blocks follow the generated pairing pattern `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`, with mask values expressed as 16-bit hex constants ending in `L`.

The chunk begins in the middle of `C20_PHY_CR3_LANEX_DIG_ASIC_TX_OVRD_IN_5`, starting at `TX_LANE_DSKW_EN_OVRD_EN__SHIFT`, and ends in the middle of `C20_PHY_CR3_LANEX_DIG_ANA_XF_RX_DAC_CTRL_SEL`, after `RX_ANA_CAL_DAC_CTRL_SEL_MASK` but before the matching `RESERVED_15_6_MASK`.

## APIs And Data Defined

The exported API surface is a large set of C preprocessor macros consumed by register access code. The naming convention is:

- `C20_PHY_CR3_LANEX_DIG_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within the register.
- `C20_PHY_CR3_LANEX_DIG_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.
- `RESERVED_*` field macros: generated definitions for reserved bit ranges, useful for full register maps but generally not intended as programmed feature fields.

Major register families covered in this range:

- ASIC TX controls: tail of `ASIC_TX_OVRD_IN_5`, `ASIC_TX_OVRD_OUT`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_0..3`, `ASIC_TX_ASIC_OUT`, and `ASIC_TX_OVRD_MISC`. Fields include TX request/acknowledge, detect-RX result, calibration status, lane loopback, transceiver mode, reset, inversion, data enable, pstate, rate, width, cursor settings, DCC range, async FIFO, deskew, KR driver enable, clock deskew, VREG bypass, and miscellaneous overrides.
- TX power and timing controls: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0..5`, `TX_CTL`, and `TX_STATUS`. These define per-power-state analog/digital enables, reference generator, VCM hold, reset, serial/data enable, RX detect allowance, VBOOST allowance, DCC enable, bleeder enables, word clock enable, power-up delays, skip controls, DCC write controls, and TX power-state/status bits.
- TX DCC, stats, clock alignment, FIFO, and LBERT: `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_LVL_CALC_STAT`, and `TX_FIFO_CTL`. These define DCC IDAC offset overrides, DCC FSM status, sample/stat counter setup and readback, comparator clock settings, clock alignment retrigger/status, LBERT mode/pattern fields, TX calibration code status, and FIFO bypass/read pointer controls.
- Analog TX transfer blocks: `ANA_XF_TX_OVRD_OUT_0..3`, termination-code override outputs, TX DCC calibration controls, TX stat equalization override/readback blocks, `ANA_XF_TX_STAT_IN_0`, and `ANA_XF_TX_ANA_CREG00..05` plus CREG override registers. Fields cover analog clock/data/serial/reset enables, PLL clock enables, refgen, VCM hold, VREG/bleeder controls, data rate/ref selection, RX detect, VBOOST, async reset, termination code, DCC calibration mux/control/data, equalization coefficients, cursor/IBOOST state, analog test bus controls, oscillator selections, VREG modes, pull-up/down, JTAG, and override gates.
- ASIC RX controls: `ASIC_RX_OVRD_IN_0..4`, signal-detect and VCO override inputs, RX equalization override inputs `EQ_IN_0..11`, RX override outputs, `RX_ASIC_IN_0..3`, CDR/VCO ASIC input, RX EQ ASIC inputs, RX ASIC output, and RX misc override. Fields include RX request/ack, pstate/rate/width, detect/reset/signal-detect controls, CDR/VCO controls, DFE tap values, CTLE/VGA/attenuation settings, slicer/VCO/DCC controls, fast flags, valid/lost signals, and per-field override-enable bits.
- RX power, VCO calibration, CDR, and DPLL controls: `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, `RX_PWRUP_TIME_0..1`, `RX_CTL`, `RX_STATUS`, `RX_VCOCAL_*`, `RX_LBERT_*`, `RX_CDR_CDR_CTL_0..4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and DPLL frequency bounds. Fields cover RX analog power-state enables, AFE/CDR/deserializer/DFE/clock controls, power-up timing, power-state machine status, VCO calibration reset/skip/continuous modes, VCO timing and status, LBERT error/status, CDR frequency/phase behavior, and DPLL tuning/bounds.
- RX adaptation and status controls: `RX_ADPTCTL_ADPT_CFG_0..12`, reset/adaptation status registers, DFE/CTLE/VGA/attenuation status, slicer and VDAC offset registers, DCC IDAC offsets, fast flags, SSM configuration/final code, RX stat match/control/count registers, IQC reset/config/status. These macros describe configuration knobs and readback fields for RX adaptation algorithms and statistics collection.
- Analog RX transfer blocks: `ANA_XF_RX_CTL_OVRD_OUT`, `ANA_XF_RX_PWR_OVRD_OUT_0..1`, signal-detect calibration, VCO override outputs, RX calibration, VDAC range select, DAC control, AFE trim, DAC-control override, and the start of DAC-control select. Fields cover RX analog clocking, data rate, DIV4/DIV16.5, DFE enable, bypass slicer, async reset, AFE/CDR/deserializer/bleeder/VREG power controls, signal-detect tuning, VCO enable/startup/counter/frequency tune, calibration muxes, slicer calibration, DAC settings, AFE trim, and override enables.

## Control Flow

There is no runtime control flow. The preprocessor content is a flat sequence of macro definitions with register-block comments used as generated section headers.

The ordering is the hardware register-map order for this part of the C20 PHY CR3 lane digital namespace:

1. Finish the already-open TX override block.
2. Define TX ASIC-facing, power, DCC, statistic, clock-align, FIFO, LBERT, and analog TX field masks.
3. Define RX ASIC-facing, equalization, power, VCO calibration, CDR/DPLL, adaptation, statistic, IQC, and analog RX field masks.
4. Stop inside the `ANA_XF_RX_DAC_CTRL_SEL` block.

Runtime sequencing, polling loops, delays, and locking are all in consumers that include this header and pair these field macros with register offsets.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write MMIO, mutate driver state, or synchronize with hardware.

The constants do indirectly control hardware behavior when AMDGPU display code uses them with register access helpers. Incorrect values in this range could affect TX/RX lane bring-up, power-state transitions, RX detect, clock/data enables, VCO calibration, CDR/DPLL tuning, equalization/adaptation, DFE/CTLE/VGA settings, signal detection, statistics collection, LBERT diagnostics, DCC calibration, analog override paths, and status polling.

The shift and mask values encode 16-bit register layouts. Consumers rely on the invariant that each `_MASK` covers the field width implied by the corresponding `__SHIFT` and that reserved masks are not treated as writable feature bits unless the hardware programming guide explicitly allows it.

## Dependencies

Visible and inferred dependencies:

- Matching register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk supplies field positions but not register addresses.
- AMDGPU DCN/DC display code and PHY programming paths include generated ASIC register headers and use these macros through register helper layers such as field update/read macros. This chunk alone does not show those helpers.
- The `C20_PHY_CR3_LANEX_DIG` namespace implies a lane-parameterized PHY register block. Instance selection and address construction are external to this shift/mask header.
- Hardware register database generation is an external dependency. Local source inspection can verify naming and pairing patterns but not whether a field value matches silicon documentation.
- The constants must remain synchronized with other generated headers for the same ASIC family, especially offset headers and any default-value or register-list tables.

## Risks And Invariants

- Boundary risk: the first visible line is part of `ASIC_TX_OVRD_IN_5`, but the block marker and shifts for `TX_DCC_CTRL_RANGE`, `TX_DCC_CTRL_RANGE_OVRD_EN`, `TX_ASYNC_FIFO_EN`, and `TX_LANE2LANE_DSKW_EN` are before this chunk.
- Boundary risk: the last visible block, `ANA_XF_RX_DAC_CTRL_SEL`, is incomplete. The `RESERVED_15_6_MASK` line is immediately after this chunk.
- Shift/mask pairing is the core invariant. A changed shift without the corresponding mask, or a mask with the wrong width, would silently corrupt field updates in consumers.
- Many fields occur in value/override-enable pairs, such as analog enable plus `_OVRD_EN`. Programming the value bit without the matching override-enable bit may have no effect, while setting override-enable bits accidentally can force hardware out of firmware or state-machine control.
- Reserved field masks are present throughout the generated map. Consumers must avoid write patterns that modify reserved bits unless existing helper code masks and preserves them correctly.
- TX and RX blocks contain power, reset, clock, calibration, and analog trim fields. Wrong values can cause link-training failures, unstable PHY clocks, incorrect equalization, bad signal detection, failed RX/TX calibration, or writes to unrelated bit positions.
- The namespace is highly repetitive. Fields differ by small suffixes such as `P0/P0S/P1/P2`, `IN/OUT`, `OVRD_IN/OVRD_OUT`, `DIFF/CM`, `EVEN/ODD`, and DFE tap numbers, making generated or manual edits prone to near-name mistakes.
- This header exports global preprocessor symbols. Including incompatible generated ASIC-family headers in one translation unit can cause macro redefinition conflicts or incorrect field layout selection.

## Unresolved Cross-Chunk References

- Lines before 183188 contain the start of `C20_PHY_CR3_LANEX_DIG_ASIC_TX_OVRD_IN_5`, including the block comment and the first four field shifts.
- Line 185583, outside this range, completes `C20_PHY_CR3_LANEX_DIG_ANA_XF_RX_DAC_CTRL_SEL` with `RESERVED_15_6_MASK`; following lines begin `ANA_XF_RX_DCC_CAL_DAC_CTRL_RANGE`.
- File-level include guard, license/header comments, earlier C20 PHY register families, later RX analog/AFE blocks, and the final `#endif` are outside this chunk.
- Address offsets for these fields are outside this file or in other chunks of the generated register set; this slice cannot map a field macro to an MMIO address by itself.
- Actual legal programming sequences for pstate changes, VCO/CDR calibration, adaptation, DCC calibration, signal detection, LBERT, and analog override behavior are not encoded here and must be resolved in consumer driver code or hardware documentation.
