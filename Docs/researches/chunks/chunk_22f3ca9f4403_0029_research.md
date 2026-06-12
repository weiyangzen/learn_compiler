# Chunk Research: chunk_22f3ca9f4403_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 66786-69143

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header for the AMD display PHY/control subsystem. The visible range is data-only C preprocessor content: register-field `__SHIFT` and `_MASK` constants, grouped by register comments such as `//DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_1`.

The range is entirely within the `dpcssys_dpcssys_cr3_dispdec` address block introduced earlier in the file. It starts in the middle of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`, after that register's shifts and early masks, and ends in the middle of `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0`, before the rest of that register's shifts and all of its masks.

Visible content covers the end of CR3 lane 1 digital ASIC RX override definitions, a broad set of CR3 lane 1 digital/analog TX and RX control/status fields, and the beginning of CR3 lane 2 digital ASIC override and in/out fields.

## APIs And Data Defined

- The public API surface is generated preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants describe bit positions and bit masks for 16-bit and wider DPCS indexed-register fields. Values are hexadecimal integer literals, with masks conventionally suffixed by `L`.
- This chunk contains 2,141 visible `#define` lines: 1,073 shift constants and 1,068 mask constants. The shift/mask count differs because the requested line range cuts through register definitions at both ends.
- There are 217 visible register comment headings. These headings are not C declarations, but they define the grouping expected by generated consumers and by humans reading the register map.

Major visible register families include:

- Lane 1 digital ASIC RX override and status fields: `DIG_ASIC_RX_OVRD_IN_0..6`, `RX_OVRD_EQ_IN_0..1`, `RX_OVRD_OUT_0`, `RX_ASIC_IN_0..1`, `RX_EQ_ASIC_IN_0..1`, `RX_CDR_VCO_ASIC_IN_0..1`, and `RX_ASIC_OUT_0`.
- Lane 1 digital ASIC TX fields: `TX_ASIC_IN_0..2`, `TX_ASIC_OUT`, `TX_OVRD_IN_5`, and `TX_OVRD_OUT_1`.
- Lane 1 TX power-control and calibration fields: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, TX power-up timing registers, DCC bank/data/DAC controls, TX clock alignment, and TX LBERT control.
- Lane 1 RX power-control, VCO calibration, CDR, DPLL, adaptation, statistics, MPHY, and LBERT fields.
- Lane 1 digital-to-analog override/status fields for TX output, TX termination, TX equalization, RX control/power/VCO/calibration/DAC/slicer/signal-detect, MPHY, and TX DCC DAC override outputs.
- Lane 1 analog TX/RX fields: TX override measurement/power/alternate bus/ATB/DCC/termination/misc/reserved registers and RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved registers.
- Lane 2 digital ASIC fields beginning at `DIG_ASIC_LANE_OVRD_IN`, then TX override/in/out registers, RX override/in/out registers, lane loopback fields, TX ASIC input/output fields, and the beginning of `RX_ASIC_IN_0`.

Representative field semantics visible in the names include request/ack handshakes, override-enable bits, reset/data-enable/invert/low-power/disable controls, power states and rates, lane width, PLL and VCO calibration values, CDR tracking/SSC/alignment, equalization taps and CTLE/VGA/AFE settings, termination controls, LBERT test controls, statistics match/counter controls, analog test-bus selection, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. It contains no functions, inline helpers, conditionals, loops, structs, or enums.

Runtime behavior is affected indirectly when consuming code includes `dpcs_4_2_2_sh_mask.h` together with the matching offset header and uses token-pasted register-field macros to build read/modify/write operations. A typical consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Register tables or helper macros identify a DPCS indexed register such as `ixDPCSSYS_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_0`.
3. Field helpers use this header's `__SHIFT` and `_MASK` constants to isolate, insert, or update named bitfields.
4. The resulting value is read from or written to hardware through AMD display MMIO/indexed-register access helpers outside this file.

Because this is field metadata, the control-flow risk is indirect: an incorrect shift or mask can make later code program the wrong field while all C control flow still appears normal.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used by C code that accesses DPCS CR3 lane registers.
- Hardware state affected by consumers includes PHY lane reset and enable sequencing, TX/RX power states, data path enables, PLL/MPLL and VCO calibration, CDR behavior, RX adaptation/equalization, analog termination, signal-detect behavior, loopback/test modes, LBERT test state, statistics counters, and analog test bus routing.
- Override registers have paired value and enable fields, for example `*_OVRD_EN` patterns. Consumers generally must set both the override value and its enable bit for a forced value to take effect.
- Many fields are reserved ranges. Consumers should preserve reserved bits through masked updates unless the hardware programming guide explicitly says otherwise.

## Dependencies

- The matching offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, which defines `ixDPCSSYS_CR3_*` register indexes for the field groups in this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both the offset and shift/mask headers and defines DPCS base segment constants for DCN 3.1.5.
- This header depends on exact generated naming conventions. Consumers commonly paste register and field tokens into names ending in `__SHIFT` or `_MASK`.
- Related generated variants such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h` contain closely similar DPCS field maps, but this file is the specific DPCS 4.2.2 contract.
- The actual read/write helpers, register-table macros, and hardware sequencing logic are outside this header, primarily in AMD display resource, link/PHY, clock, and hardware-sequencing code.

## Risks And Invariants

- Exact bitfield fidelity is the main invariant. A one-bit error in a shift or mask can silently corrupt adjacent control fields in PHY programming.
- The requested range is not a syntactically or semantically complete standalone header slice. It begins after the `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0` shift definitions and ends before the complete `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0` mask set.
- Shift and mask definitions are expected to pair by identical `<REGISTER>__<FIELD>` prefixes. Cross-chunk splits mean local pair-count validation will report false mismatches at both boundaries.
- Register names encode lane number, digital/analog side, direction, and block. Copying lane 1 definitions to lane 2, or mixing `DIG_ASIC_*` and `ANA_*` groups, can compile while programming the wrong hardware register.
- Reserved masks such as `RESERVED_15_10_MASK` are intentional field definitions. Tools must not delete them merely because they represent reserved space.
- Many override-control groups use value/enable pairs. Setting only the value mask or only the enable mask is usually insufficient and may leave hardware under normal sequencer control.
- Lowercase field names appear in analog blocks, for example `ovrd_clk_shift` and `meas_atb_cal_mux`. Case normalization would break token-pasting consumers.
- Because this is generated code, manual edits are high risk unless regenerated from the authoritative register database and compared against neighboring ASIC variants.

## Unresolved Cross-Chunk References

- Lines before 66786 contain the start of `DPCSSYS_CR3_LANE1_DIG_ASIC_RX_OVRD_IN_0`, including its comment heading, all shift definitions, and the early masks for `REQ`, `DATA_EN`, and `PSTATE`.
- Lines after 69143 contain the remainder of `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0`, including additional shifts and all masks, then later lane 2 RX ASIC/equalization/CDR/output definitions.
- The file-level include guard, license, earlier address-block comments, and final `#endif` are outside this chunk.
- The numeric register indexes corresponding to these field groups live in `dpcs_4_2_2_offset.h`, not in this shift/mask chunk.
- The code paths that decide when to program these TX/RX/analog fields are outside the requested range, so field-level intent can be inferred from names but not fully validated from this chunk alone.
