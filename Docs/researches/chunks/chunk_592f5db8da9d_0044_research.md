# Chunk Research: chunk_592f5db8da9d_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 105672-108056

## Scope

This chunk is a generated bitfield shift/mask slice for DCN 4.1.0 DPCSSYS CR2 registers. It starts in the middle of the `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_*` group, at the mask definitions for `MPLLA_ASIC_IN_2` followed by `MPLLA_ASIC_IN_3`, and it ends on the complete `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN` field group. The next register group, `DPCSSYS_CR2_LANE1_DIG_ASIC_TX_ASIC_IN_0`, begins immediately after this requested range.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, branches, loops, or mutable objects. The visible API surface is 2,188 `#define` lines: 1,100 `__SHIFT` macros and 1,088 `_MASK` macros, grouped under 197 register-name comments.

## APIs And Data Defined

- Every field is exported as paired macros named `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`.
- The constants describe bit positions and bit masks for indirect/indexed DPCS PHY registers, not register addresses. Matching offset headers use `ixDPCSSYS_CR2_*` names for addresses such as `ixDPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_3` and `ixDPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN`.
- Most masks in this slice are 16-bit values with `L` suffixes, such as `0xFFFFL`, `0xFC00L`, or `0x8000L`; some sibling generated DPCS headers represent the same fields with zero-extended 32-bit masks.
- The visible support/PLL groups cover MPLLA/MPLLB spread-spectrum peak and step size fields, PLL enable/divider/fractional settings, HDMI/div clock selectors, bandgap and charge-pump controls, prescaler and resistor-tune analog controls, MPLLAB analog misc/control/override fields, clock/reset timing, and RTUNE status/configuration fields.
- The visible power-control groups cover `DPCSSYS_CR2_SUP_DIG_MPLLA_MPLL_PWR_CTL_*` and `DPCSSYS_CR2_SUP_DIG_MPLLB_MPLL_PWR_CTL_*`, including override enables, power-state status, DAC maximum range, lock timers, PCLK stable timers, calibration, analog DAC output, and SSC spread type.
- The visible lane 0 groups cover digital ASIC override inputs/outputs, lane loopback controls, TX ASIC input/output state, RX ASIC output state, TX pstate controls for P0/P0S/P1/P2, TX power-up timers, DCC DAC controls, TX clock alignment, LBERT control, RX statistic/match/counter controls, digital-to-analog override outputs, lane analog TX measurement/power/ATB/DCC/termination/misc/vreg controls, and reserved analog fields.
- The visible lane 1 groups start the same repeated lane schema: lane override input, TX override input/output groups, RX override inputs including CDR/alignment/termination/equalization fields, RX override output, and lane loopback control.

## Control Flow

There is no runtime control flow inside the chunk. These macros participate in control flow only when included by register access tables or token-pasting register helper macros elsewhere.

The typical consuming flow is:

1. A DCN/DPCS implementation includes an ASIC offset header and this matching shift/mask header.
2. Register-list macros paste a register and field name into the generated `__SHIFT` and `_MASK` constants.
3. MMIO or indirect register helpers combine offset constants with field masks and shifts to construct read-modify-write operations.
4. Hardware state changes occur in the consumers, not in this header.

Because this chunk contains only field positions, it cannot identify which consumers program each register. The same DPCSSYS CR2 field families are mirrored in other generated `dpcs_*_sh_mask.h` files and paired with `dpcs_*_offset.h` indexed register addresses.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware state fields for display PHY support logic, PLLs, analog trim/control, calibration, lane TX/RX state, lane power sequencing, debug/statistics, and override paths.
- Consumers using these fields can affect link bring-up, clock generation, spread-spectrum behavior, HDMI/divided pixel clocks, analog bandgap/reference generation, resistor tuning, PLL lock timing, transmitter pstate transitions, DCC calibration, loopback, RX adaptation/equalization, and PHY test/measurement paths.
- Fields with `*_OVRD_EN` or `*_OVRD_OUT` names indicate explicit override gates or override output controls. Incorrect use can force hardware away from normal automatic sequencing.
- Fields with `RESERVED_*` masks are generated as addressable bit ranges but should be treated as reserved hardware bits unless a consuming register spec says otherwise.

## Dependencies

- This file depends on the surrounding generated DCN 4.1.0 register-map contract: macro names must match the corresponding register offset/index definitions used by AMD display code.
- The corresponding DPCS offset information is outside this source path. Nearby generated DPCS headers show indexed address macros named `ixDPCSSYS_CR2_*`, while this chunk supplies only field shifts and masks.
- Consumers are expected to be AMD display register access macros and tables, commonly built around token-pasted register/field names and read-modify-write helpers.
- Related generated headers for other ASIC versions, such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain closely related DPCSSYS CR2 field definitions. They are useful for comparison but are not substitutes for this DCN 4.1.0 contract.
- Hardware semantics beyond field names are external to this chunk. The generator source or ASIC register database is not present in the requested range.

## Risks And Invariants

- Exact macro spelling is an API invariant. Token-pasting consumers require the register and field names to remain unchanged.
- Every generated field should keep its shift and mask synchronized. A wrong shift can make a correct-looking mask write the wrong value; a wrong mask can preserve or overwrite unrelated bits.
- Reserved-bit masks must not encourage ordinary software writes to reserved fields. They are part of the generated map, but consumers should normally avoid changing them.
- Lane 0 and lane 1 blocks are heavily repeated. Copy/paste or generator errors that mix `LANE0` and `LANE1` names can compile while targeting the wrong physical lane.
- MPLLA and MPLLB blocks are similarly repeated. A mismatch between `MPLLA` fields and `MPLLB` register names would be difficult to catch at compile time if macro names still exist.
- Override-enable fields carry high behavioral risk because they can bypass hardware-managed PHY state machines for PLL, lane, TX, RX, termination, calibration, or analog controls.
- The chunk begins mid-register group: `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2` starts before line 105672, so a chunk-local pair/completeness check will not see all of that register's shift definitions.
- The chunk ends exactly after `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN`; the following lane 1 TX ASIC input fields are outside this range, so this is not the complete lane 1 block.

## Unresolved Cross-Chunk References

- Lines before 105672 contain the beginning of `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2` and earlier CR2 support/override definitions needed for a complete support-PLL picture.
- Lines after 108056 contain the rest of the lane 1 digital/analog register fields and later DPCSSYS CR2 groups.
- The matching offset/index macros for these DPCSSYS CR2 registers are not in this chunk. Absolute register access cannot be resolved from masks and shifts alone.
- The code paths that program these fields are outside the requested range, likely in AMD display DPCS/PHY/link initialization and register helper code.
- The authoritative generator input or register database is not visible, so field names expose likely hardware purpose but not all legal values, sequencing constraints, or reset defaults.
