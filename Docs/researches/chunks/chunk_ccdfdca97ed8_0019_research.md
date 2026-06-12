# Chunk Research: chunk_ccdfdca97ed8_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 43798-46200

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask register header for AMDGPU display/PHY programming. It contains C preprocessor constants only: `#define` symbols for bit positions and masks. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts at the final mask field of `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`, then covers SUP digital analog override/status fields, all visible Lane0 TX-oriented digital/analog fields, and a large Lane1 digital TX/RX configuration/status region. It ends inside `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`, after only that register's first shift macro. The chunk contains 2,173 visible `#define` lines and 230 visible register-comment blocks.

## APIs And Data Defined

- The public API is a generated set of macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the field's least-significant bit position within a hardware register, for example `DPCSSYS_CR2_LANE0_DIG_ASIC_TX_OVRD_IN_0__REQ__SHIFT 0x0`.
- Mask macros encode the field bit mask, for example `DPCSSYS_CR2_LANE0_DIG_ASIC_TX_OVRD_IN_0__REQ_MASK 0x0001L`.
- Most visible registers are 16-bit-style field maps with masks such as `0x0001L`, `0x03FFL`, `0x7FFFL`, `0x8000L`, or reserved upper/lower bit ranges.

Major register families visible in this chunk:

- `DPCSSYS_CR2_SUP_DIG_ANA_*`: MPLLB analog override fields, RTUNE control, analog status, bandgap/reference regulator override controls, and MPLLA/MPLLB PMIX override controls.
- `DPCSSYS_CR2_LANE0_DIG_ASIC_*`: Lane0 ASIC-facing lane/TX/RX override inputs and outputs, including TX request, pstate, rate, width, MPLLB select, data enable, main/pre/post cursors, HDMI mode, clock-ready, detect-RX, invert, low-power detect, DC coupling, extended FIFO, MPHY mode, async drive, PMA symbols, beacon/nyquist, and reserved fields.
- `DPCSSYS_CR2_LANE0_DIG_TX_PWRCTL_*`: Lane0 TX pstate configuration for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; DCC bank address/data; DCC DAC control/range/selection/ack/address.
- `DPCSSYS_CR2_LANE0_DIG_TX_CLK_ALIGN_*` and `DPCSSYS_CR2_LANE0_DIG_TX_LBERT_*`: Lane0 TX clock alignment controls and loopback/BERT controls.
- `DPCSSYS_CR2_LANE0_DIG_RX_STAT_*`: Lane0 RX statistics setup, match masks/patterns, statistic source/control selection, sample counters, statistic counters 0-6, calibration comparator clock control, and statistic stop.
- `DPCSSYS_CR2_LANE0_DIG_ANA_TX_*` and `DPCSSYS_CR2_LANE0_ANA_TX_*`: Lane0 analog TX override outputs, termination code, EQ controls, analog status, DCC DAC overrides, measurement/power overrides, alternate/test bus controls, DCC control, termination code control, override clock, miscellaneous fields, and reserved registers.
- `DPCSSYS_CR2_LANE1_DIG_ASIC_*`: Lane1 lane/TX/RX ASIC override and ASIC signal fields. Compared with Lane0 in this chunk, Lane1 includes more RX-side override/input coverage: RX pstate/rate/width/request/data controls, AC/DC coupling, term, CDR, equalizer, VCO, EQ ASIC inputs, CDR/VCO ASIC inputs, RX outputs, and OCLA.
- `DPCSSYS_CR2_LANE1_DIG_TX_PWRCTL_*`: Lane1 TX pstate, power-up timing, DCC bank, DCC DAC, TX clock alignment, and TX LBERT fields mirroring the Lane0 TX power/control pattern.
- `DPCSSYS_CR2_LANE1_DIG_RX_PWRCTL_*`: Lane1 RX pstate configuration for `P0`, `P0S`, `P1`, and `P2`, plus RX power-up timing fields.
- `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_*`, `DPCSSYS_CR2_LANE1_DIG_RX_CDR_*`, and `DPCSSYS_CR2_LANE1_DIG_RX_DPLL_*`: Lane1 RX VCO calibration controls/timers/status, CDR controls/status, DPLL frequency, and DPLL frequency bounds.
- `DPCSSYS_CR2_LANE1_DIG_RX_ADPTCTL_*`: Lane1 RX adaptation controls and status, including adaptation configuration, reset controls, attenuation/VGA/CTLE/DFE tap status, VDAC offsets, slicer controls, DAC control selection, and CR bank address/data.
- `DPCSSYS_CR2_LANE1_DIG_RX_STAT_*`: Lane1 RX statistic fields analogous to Lane0's RX statistic block.
- `DPCSSYS_CR2_LANE1_DIG_MPHY_RX_*` and `DPCSSYS_CR2_LANE1_DIG_ANA_TX_*`: Lane1 MPHY RX PWM/termination/stable-count fields and the start of Lane1 analog TX override/termination/EQ fields.

## Control Flow

This chunk has no runtime control flow. It contributes compile-time constants that downstream AMDGPU display and PHY code can use to compose MMIO register values.

The typical consuming flow is:

1. A DPCS 4.2.3 consumer includes this `*_sh_mask.h` header with the matching offset/address header.
2. Register helper macros or direct field-update code token-paste or reference a register/field name to retrieve the `__SHIFT` and `_MASK` symbols.
3. The mask isolates a field and the shift positions an encoded value for a read/modify/write operation.
4. The resulting MMIO access programs or observes DPCS SUP, lane, TX power, RX power, RX calibration, CDR/DPLL, adaptation, statistics, and analog TX state.

Although there are no branches here, incorrect constants can alter downstream control decisions. For example, polling a `*_DONE`, `*_ACK`, `*_STATUS`, `*_LOCKED`, `*_LOSS`, or counter-completion field with the wrong mask can make higher-level driver code wait incorrectly, clear the wrong event, or treat a lane as trained/configured when the hardware is not in that state.

## State And Data Effects

- The macros themselves are immutable compile-time data and perform no reads or writes.
- Consumers use these constants to mutate hardware state for DisplayPort/PHY lane behavior: TX/RX enablement, pstate selection, data rate/width, cursor/EQ shaping, PLL/MPLL/PMIX/RTUNE/termination controls, DCC DAC programming, RX adaptation, CDR/DPLL/VCO calibration, statistic counters, and MPHY-specific options.
- Several fields represent observed hardware state rather than persistent configuration, including analog status bits, DCC DAC acknowledgements, TX/RX ASIC output signals, VCO calibration status, CDR status, DPLL frequency capture, adaptation status fields, RX statistic counts, and sample-count done bits.
- Many registers expose override-enable pairs. A value field such as `REQ`, `PSTATE`, `RATE`, cursor, termination, or EQ field is commonly paired with an `*_OVRD_EN` field that determines whether the supplied value takes control from hardware/default logic.
- Reserved fields are explicitly represented with masks. Consumers should preserve reserved bits unless hardware documentation or established driver code requires otherwise.
- Counter and status fields such as `STAT_CNT_*`, `SMPL_CNT1_DONE`, `VLD_LOSS_CLR`, `SC1_STOP`, `RX_VCO_CAL_DONE`, and LBERT error/status fields may have read/clear or trigger semantics that are not encoded by the macro shape alone.

## Dependencies

- This header is only the shift/mask half of the generated register API. It depends on the matching DPCS 4.2.3 register offset header for absolute MMIO addresses and any register index mapping.
- Consumers depend on AMDGPU/DC register helper conventions that combine offset macros with these shift/mask symbols for packed field updates.
- The visible naming ties the constants to DPCS CR2 SUP and Lane0/Lane1 hardware blocks. The chunk does not define lane ownership, instantiation count, reset ordering, or which display links exercise each block.
- The numeric values appear generated from an ASIC register database. The generator and hardware specification are outside this chunk, so this file should be treated as an ABI-like hardware contract rather than ordinary hand-authored logic.
- Neighboring chunks provide missing context at both boundaries and the rest of the Lane1 analog TX EQ field family.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can cause a read/modify/write helper to alter the wrong hardware field.
- Every complete field should have synchronized `__SHIFT` and `_MASK` definitions. Local validation must account for this chunk starting and ending inside register definitions.
- Similar Lane0 and Lane1 register layouts invite copy/paste mistakes. The duplicated-looking pstate, power-up, DCC, statistic, and analog TX schemas are intentional but instance prefixes must not be mixed.
- Override-value and override-enable fields are semantically coupled. Setting a value mask without the corresponding `*_OVRD_EN` bit may have no effect; setting an override-enable bit with a stale value may force unintended hardware behavior.
- Status, acknowledgement, clear, and stop fields should not be treated as ordinary persistent configuration fields. Names such as `*_ACK`, `*_DONE`, `*_STATUS`, `*_CLR`, `*_STOP`, and `*_LOSS` require hardware-specific access semantics.
- Reserved masks are part of the generated ABI. Removing or renaming them can break code that uses complete field tables or generated validation, even when the reserved bits are not programmed directly.
- The `L` suffix on masks preserves the generated C literal form. Mechanical rewrites that alter literal width or signedness could affect macro arithmetic in consumers.
- The file is too large for ad hoc manual edits. Changes should come from the authoritative register generator/database or be validated against the ASIC specification and matching offset header.

## Unresolved Cross-Chunk References

- Line 43798 is only `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0__OVRD_SEL_MASK`; the corresponding comment, shift fields, and earlier masks for `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0` are in the previous chunk.
- Line 46200 is only `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0__TX_ANA_LOAD_CLK__SHIFT`; the rest of that register's shift/mask pairs and following Lane1 analog TX EQ registers continue in the next chunk.
- The matching `dpcs_4_2_3_offset.h` or equivalent offset header is outside this chunk, so register addresses, block base offsets, and address-index relationships are not verified here.
- Consumer code that sequences DPCS programming, determines write-one-to-clear behavior, and polls status bits is outside this chunk. Ordering and side effects are inferred from register/field names only.
- Hardware reset values, access permissions, field enumerations, legal value ranges, and timing requirements are not encoded by these masks and require the ASIC register specification or surrounding driver code.
