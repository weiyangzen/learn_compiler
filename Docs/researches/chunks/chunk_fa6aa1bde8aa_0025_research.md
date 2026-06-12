# Chunk Research: chunk_fa6aa1bde8aa_0025

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 59189-61581

## Scope

This chunk is a generated-style AMD DCN 3.2 register shift/mask header segment for the C20 PHY CR0 lane 0 digital register space. It contains preprocessor constants only: field `__SHIFT` values and field `_MASK` values for 16-bit register fields. There are no C functions, structs, enums, executable statements, inline helpers, or local side effects in this range.

The slice starts in the middle of `C20_PHY_CR0_LANE0_DIG_ASIC_TX_OVRD_IN_0` and ends in the middle of `C20_PHY_CR0_LANE0_DIG_ANA_XF_RX_VCO_OVRD_OUT_0`. Within those boundaries it covers 223 register groups and 2171 `#define` entries: 1082 shift macros, 1089 mask macros, and no other macro forms. About 300 of the definitions describe `RESERVED_*` bit ranges.

## APIs And Macro Surface

The API surface exported by this chunk is a set of symbolic bitfield constants used by AMD display/PHY code to pack, unpack, and modify hardware register values. Each register field follows the local naming convention:

- `C20_PHY_CR0_LANE0_DIG_<block>_<register>__<field>__SHIFT` gives the low bit position.
- `C20_PHY_CR0_LANE0_DIG_<block>_<register>__<field>_MASK` gives the already-positioned mask value, usually with an `L` integer suffix.

Major register families visible in this range include:

- ASIC transmit override and ASIC-visible transmit state: `ASIC_TX_OVRD_IN_0` through `_IN_5`, `ASIC_TX_OVRD_OUT`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_0` through `_IN_3`, `ASIC_TX_ASIC_OUT`, and `ASIC_TX_OVRD_MISC`.
- TX power control and status: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `_5`, `TX_CTL`, and `TX_STATUS`.
- TX DCC/stat/clock alignment/LBERT/FIFO blocks: `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_LVL_CALC_STAT`, and `TX_FIFO_CTL`.
- TX analog transfer and analog control/status blocks: `ANA_XF_TX_OVRD_OUT_0` through `_3`, term-code override registers, DCC calibration/configuration registers, TX EQ override/output registers, `TX_STAT_IN_0`, and `TX_ANA_CREG00` through `CREG05` plus `CREG0_OVRD` and `CREG1_OVRD`.
- ASIC receive override and ASIC-visible receive state: `ASIC_RX_OVRD_IN_0` through `_IN_4`, `ASIC_RX_OVRD_SIGDET_IN`, `ASIC_RX_OVRD_VCO_IN`, `ASIC_RX_OVRD_EQ_IN_0` through `_IN_11`, `ASIC_RX_OVRD_OUT_0`, `ASIC_RX_ASIC_IN_0` through `_IN_3`, `ASIC_RX_CDR_VCO_ASIC_IN`, `ASIC_RX_EQ_ASIC_IN_0` through `_IN_2`, `ASIC_RX_ASIC_OUT_0`, and `ASIC_RX_OVRD_MISC`.
- RX power, VCO calibration, CDR, DPLL, adaptation, statistic, IQC, and analog transfer blocks: `RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_LBERT_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, `RX_STAT_*`, `RX_IQC_CTL_*`, and the beginning of `ANA_XF_RX_*`.

Representative fields expose PHY control concepts such as clock-ready, reset, invert, data-enable, request/acknowledge, low-power detect, P-state, rate, width, MPLL select, TX/RX data rates, power enables, VCO/CDR controls, DFE/CTLE/VGA adaptation, slicer levels, DCC offsets, LBERT pattern/error controls, sampling counters, statistic match patterns, and analog override enable bits.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual preprocessing order:

1. The C preprocessor reads field constants in file order.
2. Downstream C code includes this header, then uses these macros in register read/modify/write helpers or generated register tables.
3. The `*_MASK` and `*__SHIFT` pairs are intended to be combined by callers. This header does not perform masking, shifting, validation, or register access itself.

The comment lines such as `//C20_PHY_CR0_LANE0_DIG_TX_PWRCTL_TX_CTL` serve as register group separators. They do not affect preprocessing behavior.

## State And Data Semantics

The persistent state represented by this chunk is hardware register layout, not software-owned mutable state. The macros describe where hardware fields live inside their corresponding 16-bit registers.

Important state categories encoded here:

- Override controls: many fields use paired value and enable names, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or signal names plus `*_OVRD_EN`. Callers generally need to set both the desired override value and the corresponding enable bit for the override to take effect in hardware.
- TX datapath state: transmit power-state fields, equalization cursor fields (`TX_PRE_CURSOR`, `TX_MAIN_CURSOR`, `TX_POST_CURSOR`), DCC control/range fields, FIFO and lane deskew enables, calibration status, and LBERT pattern fields.
- RX datapath state: receive power-state fields, analog front-end/CDR/deserializer/clock enables, VCO calibration controls/status, CDR/DPLL frequency and lock-related controls, signal detect calibration, data-rate controls, and IQ correction controls.
- RX adaptation state: attenuation, VGA, CTLE, DFE tap status, slicer offsets, reset behavior, fast flags, steady-state machine configuration, and final-code fields.
- RX/TX statistic state: load values, data masks, match pattern controls, sample counters, statistic counters, counter freeze/stop controls, and clock controls for calibration comparison logic.
- Reserved ranges: `RESERVED_*` macros are present throughout. They document occupied or unavailable bit ranges and should normally be preserved during register writes.

Because this is a mask/shift header, no state transitions are implemented here. State transitions occur in whichever driver code writes the hardware registers using these constants.

## Dependencies

This chunk depends on the surrounding generated register header for completeness:

- The file likely pairs with offset/register-address headers in the same AMD DCN ASIC register include tree. This chunk provides field positions and masks, not register addresses.
- Callers depend on standard preprocessor inclusion and on AMDGPU/DCN register access helpers elsewhere in the driver tree.
- The constants are specific to DCN 3.2 C20 PHY CR0 lane 0. Similar lane, PHY, or DCN-version headers may define parallel names with different prefixes or bit layouts.
- The start and end register groups are incomplete inside this chunk, so full semantic use of those two groups depends on adjacent chunks.

No local includes, compile-time conditionals, external libraries, functions, or generated data tables are introduced in this range.

## Risks And Edge Cases

- The chunk is generated or generated-like hardware description content. Manual edits are high risk because they can be overwritten by regeneration or desynchronize the header from hardware specifications.
- Incorrect shift or mask values can cause register writes to touch the wrong bits, including reserved bits or neighboring control fields. That can affect PHY power, reset, calibration, link training, or signal integrity behavior.
- Many override registers require coordinated enable/value programming. Using only a value mask without the matching override-enable mask can silently leave hardware-controlled behavior unchanged.
- Reserved masks are visible but should not be treated as writable feature fields. Register writes should preserve existing values for reserved bits unless hardware documentation explicitly says otherwise.
- The constants use 16-bit-looking masks with `L` suffixes. Callers that combine them with wider register access types should rely on the mask values rather than assume full-register width from the C integer type.
- Several fields span multiple bits, such as rates, widths, P-states, cursor settings, counters, DFE/CTLE/VGA values, and VCO/frequency controls. Callers must shift unmasked field values before ORing, or use helper macros that perform field insertion.
- The range includes both status/output fields and control/input fields. Treating status masks as writable controls, or control masks as readback status, would be a usage bug outside this header.
- The slice boundary hides part of `ASIC_TX_OVRD_IN_0` and part of `ANA_XF_RX_VCO_OVRD_OUT_0`, so audits restricted to this chunk alone may miss required paired fields for those two registers.

## Unresolved Cross-Chunk References

- Lines before 59189 contain the comment header and early shift definitions for `C20_PHY_CR0_LANE0_DIG_ASIC_TX_OVRD_IN_0`, including fields such as `CLK_RDY_OVRD_VAL`, `CLK_RDY_OVRD_EN`, `RESET_OVRD_VAL`, `RESET_OVRD_EN`, and other early field shifts. This chunk begins at `PSTATE_OVRD_VAL__SHIFT` and then includes the masks for the whole register.
- Lines after 61581 complete `C20_PHY_CR0_LANE0_DIG_ANA_XF_RX_VCO_OVRD_OUT_0`, including the remaining shifts, masks, and reserved range for the VCO counter and clock controls.
- Register address definitions, any generated address-index macros, and the actual driver call sites that read or write these fields are outside this line range.
- Semantic meanings of enumerated numeric values for multi-bit fields such as data rate, P-state, width, EQ levels, adaptation modes, statistic selectors, and VCO/CDR tuning are not described in this header segment; those must come from hardware documentation, adjacent generated headers, or caller code.
