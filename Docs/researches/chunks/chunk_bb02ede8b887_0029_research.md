# Chunk Research: chunk_bb02ede8b887_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 69403-71793

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR0 lane register fields. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or inline helpers.

The range starts in the middle of `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`, with only the final two mask definitions visible. It then covers the end of lane 1 analog RX field definitions, nearly all of lane 2 digital/analog field definitions in this region, and ends at the first shift macro of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`. The interior is dominated by lane 2 definitions.

Visible register-comment blocks total 210: 7 for `LANE1`, 200 for `LANE2`, and 3 for `LANE3`. The chunk has 2,181 visible `#define` lines: 1,090 `__SHIFT` macros and 1,091 `_MASK` macros. The one-count mismatch is caused by the range boundaries: it begins with two mask-only lane 1 definitions and ends after one lane 3 shift-only definition.

## APIs And Data Defined

The public API surface is a generated macro namespace. Each field normally has two constants:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit position for extracting or encoding a field.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask, usually a 16-bit value with an `L` suffix.

The visible lane 1 tail includes analog RX calibration and measurement controls:

- `DPCSSYS_CR0_LANE1_ANA_RX_CAL2` final masks for calibration mux override and reserved bits.
- RX ATB/reference measurement groups: `ANA_RX_ATB_REGREF`, `ANA_RX_ATB_MEAS1`, `ANA_RX_ATB_MEAS2`, and `ANA_RX_ATB_MEAS3`.
- RX analog tuning groups: `ANA_RX_VDAC_RANGE`, `ANA_RX_CDR_VREG`, and `ANA_RX_VREG_CTRL`.

The visible lane 2 material is the main body of this chunk. It includes:

- Digital ASIC override inputs/outputs for lane, TX, RX, EQ, CDR/VCO, OCLA, and ASIC-facing status: `DIG_ASIC_LANE_OVRD_IN`, `DIG_ASIC_TX_OVRD_IN_0..5`, `DIG_ASIC_TX_OVRD_OUT*`, `DIG_ASIC_RX_OVRD_IN_0..6`, `DIG_ASIC_RX_OVRD_EQ_IN_*`, `DIG_ASIC_RX_OVRD_OUT_0`, `DIG_ASIC_*_ASIC_IN*`, and `DIG_ASIC_*_ASIC_OUT*`.
- TX power and timing controls: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0..5`, DCC DAC control/range/select/ack/address, `DIG_TX_CLK_ALIGN_TX_CTL_0`, and `DIG_TX_LBERT_CTL`.
- RX power, VCO calibration, CDR, DPLL, adaptation, status, and test controls: `DIG_RX_PWRCTL_RX_PSTATE_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_STAT_*`, `DIG_RX_LBERT_*`, and MPHY RX controls.
- Digital-to-analog override outputs for TX, RX, VCO, DAC, slicer, IQ/phase, status, term-code, MPHY, signal-detect, and DCC DAC paths: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `DIG_ANA_STATUS_*`, `DIG_ANA_MPHY_*`, and `DIG_ANA_SIGDET_*`.
- Lane 2 analog TX controls: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1/2`, `ANA_TX_DCC_*`, `ANA_TX_TERM_CODE*`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1/2`, `ANA_TX_SEL_MUX`, `ANA_TX_VREG_CTRL`, and reserved TX groups.
- Lane 2 analog RX controls: `ANA_RX_CLK_1/2`, `ANA_RX_CDR_DES`, `ANA_RX_SLC_CTRL`, `ANA_RX_PWR_CTRL1/2`, `ANA_RX_SQ`, `ANA_RX_CAL1/2`, `ANA_RX_ATB_*`, `ANA_RX_VDAC_RANGE`, `ANA_RX_CDR_VREG`, and `ANA_RX_VREG_CTRL`.

The lane 3 start includes the complete `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN` and `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_0` field definitions, plus only `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1__NYQUIST_DATA__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed through compile-time token-pasting and register-field helper macros elsewhere in the AMD display driver.

The typical consuming flow is:

1. A DCN 4.1.0 display source includes `dcn_4_1_0_sh_mask.h` with a matching offset/address header.
2. Register table macros paste a register and field name into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
3. MMIO read/modify/write helpers use the shift and mask to pack, update, or extract bitfields for hardware registers.
4. The resulting values affect DisplayPort/PHY lane bring-up, power state transitions, training/debug override paths, calibration, adaptation, and analog measurement.

Because this is data-only preprocessor content, it has no direct branches, loops, error paths, allocation, locking, or IO. Its behavioral impact is indirect through consumers that use the constants for MMIO programming.

## State And Data Effects

The chunk itself has no mutable state. Its constants describe hardware register layout for DPCSSYS CR0 lane fields.

Consumer-visible hardware state includes:

- Lane override state for TX/RX enable, request, P-state, data enable, loopback, inversion, low-power detect, DC coupling, HDMI mode, beacon, async driver, and PLL/MPLL-related selectors.
- TX equalization and drive state, including pre/main/post cursor fields, termination code fields, DCC DAC settings, and TX power-up timing.
- RX power, squelch, termination, CDR/VCO calibration, DPLL bounds, adaptation configuration, DAC/slicer settings, DFE taps, CTLE/VGA/ATT status, and sampled-statistics counters.
- Digital-to-analog bridge state used to override or observe analog TX/RX controls and status.
- Analog measurement/test bus state through ATB, VDAC, IQ/phase, regulator, and calibration mux fields.

Many fields are paired override-enable/value fields. For example, a field named like `*_OVRD_EN`, `OVRD_*`, or `*_REG` generally represents an override gate or override data value. Misprogramming either side can leave hardware using firmware/ASIC defaults, force a debug value unexpectedly, or make later training/adaptation reads misleading.

## Dependencies

- This file is protected by the global `_dcn_4_1_0_SH_MASK_HEADER` include guard opened near the top of `dcn_4_1_0_sh_mask.h`; this chunk is only a middle slice and is not a standalone header.
- Consumers need the matching DCN 4.1.0 offset/address definitions for the same register names. This chunk supplies field positions and masks, not register addresses.
- The macros are intended for AMD display register helpers that combine an MMIO address with a field mask and shift, commonly via generated register-list tables and read/modify/write helpers.
- Field semantics depend on the DCN 4.1.0 DPCSSYS hardware specification or generator database. The header exposes names and bit layout but not value enumerations, reset values, timing constraints, or safe sequencing requirements.
- Neighbor lane definitions are structurally related. Lane 1, lane 2, and lane 3 blocks repeat many names with only the lane number changed, so consumers or generator checks may compare these blocks for consistency.

## Risks And Invariants

- The core invariant is exact generated bit layout. A wrong shift or mask can silently read or write the wrong hardware bits while still compiling cleanly.
- Shift/mask pairs must remain synchronized. Most fields have both definitions in this chunk, but boundary fields do not: lane 1 `ANA_RX_CAL2` begins before the chunk, and lane 3 `DIG_ASIC_TX_OVRD_IN_1` continues after it.
- Reserved and `NC*` fields are still part of the mask namespace. Consumers should avoid treating them as ordinary programmable features unless the hardware contract explicitly allows it.
- Repeated lane blocks invite copy/paste or generation drift. A lane number mismatch in a macro name would compile only if a matching token exists, but a copied numeric field layout could still be wrong for a specific lane revision.
- Many registers are 16-bit-shaped masks in this region. Update helpers must preserve unrelated bits when changing a single field, especially where reserved high bits such as `RESERVED_15_8`, `NC15_8`, or `RESERVED_15_15` are present.
- Override controls are high-risk debug/test surfaces. Forcing TX/RX power, CDR, EQ, DAC, slicer, or VCO fields at the wrong time can destabilize link training, lane detection, or analog calibration.
- The generated ordering is useful for auditability but should not be treated as executable sequencing. Real sequencing requirements live in the driver code and hardware spec, not in this macro order.

## Unresolved Cross-Chunk References

- Lines before 69403 contain the first part of `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`, including the shift definitions and earlier masks for `AFE_PD_EQ_OFFSET`, `NC1_1`, and `CAL_MUXA_SEL_REG`.
- Lines after 71793 contain the rest of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`, including the remaining shift fields and all masks, followed by later lane 3 register groups.
- The matching DCN 4.1.0 offset header is outside this chunk, so absolute register addresses and base indexes cannot be resolved here.
- The actual driver call sites that program these DPCSSYS lane fields are outside this chunk. This report infers behavior from generated field names and visible bit layouts, not from runtime code paths.
- Value encodings for fields such as P-state, rate, width, EQ cursor settings, VCO calibration, DPLL bounds, DFE taps, ATB muxes, and DAC controls are not defined in this slice.
