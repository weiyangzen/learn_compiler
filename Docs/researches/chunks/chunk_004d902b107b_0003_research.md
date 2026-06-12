# Chunk Research: chunk_004d902b107b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 4769-7228

## Scope

This chunk is part of a generated AMD DPCS 4.2.0 register shift/mask header. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or runtime branches. The visible API surface is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for DPCS/DCIO register fields.

Within this slice there are 2090 visible `#define` entries across 362 visible register-name groups. The line range begins mid-register at `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6` and ends mid-register at `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`.

## API Surface

The exported API is macro-only. Consumers are expected to combine these macros with matching register address macros from offset headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, which defines names such as `regDCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0`, `ixDPCSSYS_CR0_SUP_DIG_REFCLK_OVRD_IN`, and `ixDPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`.

Visible macro families:

- `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED*`, `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED*`, and `DCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED*`: full-width `UNIPHY_MACRO_CNTL_RESERVED` fields for display decoder UNIPHY macro-control reserved registers. These are exposed as one `__SHIFT` and one `_MASK` per reserved register, with masks generally `0xFFFFFFFFL`.
- `DPCSSYS_CR0_SUP_DIG_*`: CR0 supervisor digital register fields for ID code, reference clock override, MPLLA/MPLLB divider and HDMI clocks, PLL overrides, spread-spectrum clocking, charge pump settings, ASIC input views, level/bandgap controls, MPLL power-control status, clock/reset timing, RTUNE configuration/status, and analog override/status outputs.
- `DPCSSYS_CR0_SUP_ANA_*`: CR0 supervisor analog register fields for prescaler, RTUNE, bandgap, MPLLA/MPLLB miscellaneous controls, overrides, ATB measurement selection, PLL control tuning, and reserved analog fields.
- `DPCSSYS_CR0_LANE0_DIG_*`: lane 0 digital register fields for ASIC lane/TX/RX overrides, TX power states/timing, DCC DAC access, TX clock alignment, LBERT test control, and RX statistic match/counter controls.

The naming convention is stable in this chunk:

- `REGISTER__FIELD__SHIFT` gives the low-bit position for `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-shifted mask for `FIELD`.
- Most visible CR0 lane/supervisor registers are 16-bit field maps using masks inside `0x0000FFFFL`; the UNIPHY reserved masks are 32-bit.

## Register Groups And State

Lines 4769-4923 finish the `dpcssys_dcio_dcio_uniphy2_dispdec` reserved UNIPHY macro-control region that began before this chunk. The slice contains the mask for reserved register 6 and complete entries for reserved registers 7-57.

Lines 4925-5100 define `dpcssys_dcio_dcio_uniphy3_dispdec` reserved UNIPHY macro-control entries 0-57. Each entry exposes a full 32-bit reserved field, suggesting this chunk is preserving hardware/register layout rather than modeling named functional behavior.

Lines 5102-5277 define the parallel `dpcssys_dcio_dcio_uniphy4_dispdec` reserved UNIPHY macro-control entries 0-57 with the same single full-width reserved field shape.

Lines 5279-6626 define `dpcssys_cr0_rdpcstxcrind` supervisor fields. This is the densest section in the chunk and tracks the CR0 DPCS transmitter control/status state:

- Reference-clock and PLL override inputs: `REFCLK_OVRD_IN`, `MPLLA_*_OVRD_IN`, `MPLLB_*_OVRD_IN`, charge pump overrides, fractional-N values, HDMI/divider clock controls, and spread-spectrum peak/step fields.
- Digital supervisor override/ASIC views: `SUP_OVRD_IN`, `PRESCALER_OVRD_IN`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `*_ASIC_IN`, `DIV_CLK_ASIC_IN`, `HDMI_CLK_ASIC_IN`, `BANDGAP_ASIC_IN`, charge pump ASIC inputs, and level ASIC inputs.
- Analog supervisor controls: `PRESCALER_CTRL`, `RTUNE_CTRL`, `BG1/BG2/BG3`, `SWITCH_PWR_MEAS`, MPLLA/MPLLB `MISC`, `OVRD`, `ATB`, `CTR`, and reserved fields.
- MPLL power-control state: duplicated MPLLA/MPLLB `MPLL_PWR_CTL_*` definitions expose override bits, FSM state, lane enables, PCLK/output/fbclk enables, calibration/reset/analog-enable/lock status, DAC range/output, lock/stable/power timing, and calibration override bits.
- RTUNE and clock/reset state: `CLK_RST_BG_PWRUP_TIME_*`, `CLK_RST_REF_PWRUP_TIME_0`, `CLK_RST_REF_VPHUD`, `RTUNE_CONFIG`, `RTUNE_STAT`, RX/TX set values, RX/TX status, RTUNE counters, and TX calibration code.
- Analog override outputs: `ANA_MPLLA_OVRD_OUT_*`, `ANA_MPLLB_OVRD_OUT_*`, `ANA_RTUNE_OVRD_OUT`, `ANA_STAT`, `ANA_BG_OVRD_OUT`, and PMIX override outputs.

Lines 6627-7228 move into CR0 lane 0 digital state:

- `ASIC_LANE_OVRD_IN`, `ASIC_TX_OVRD_IN_*`, `ASIC_TX_OVRD_OUT`, `ASIC_RX_OVRD_OUT_0`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_*`, `ASIC_TX_ASIC_OUT`, and `ASIC_RX_ASIC_OUT_0` expose lane/TX/RX override and observed ASIC state fields.
- `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, and `P2` define per-power-state transmitter settings such as equalization/pre-emphasis-related fields, enable bits, and reserved high bits.
- `TX_PWRCTL_TX_PWRUP_TIME_*` define timing fields for TX power-up, stable, and related sequencing.
- `TX_PWRCTL_DCC_*` provides CR-bank and DAC access fields, including DAC control, range, selection, acknowledgement, and address.
- `TX_CLK_ALIGN_TX_CTL_0` and `TX_LBERT_CTL` expose TX alignment and LBERT test controls.
- `RX_STAT_*` fields expose RX statistic load value, data mask, match controls for CR1A/CR1B patterns, statistic control, sample count, counters 0-6, calibration compare clock control, and the start of `STAT_CTL2`.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declaration order:

1. Complete or continue register groups under an address block comment.
2. Emit all `__SHIFT` macros for a register.
3. Emit all corresponding `_MASK` macros for the same register.
4. Move to the next register comment or address block comment.

Runtime read/modify/write behavior is external to this header. Callers must use the masks and shifts with register access helpers elsewhere in the AMD DRM driver.

## Dependencies

Direct dependencies visible from this chunk are naming and register-layout dependencies rather than include dependencies:

- Address definitions are external. This chunk provides field metadata but not register offsets; matching `dpcs_4_2_0_offset.h` entries are required to address registers.
- Field semantics depend on AMD DPCS hardware definitions. Many names encode hardware state directly (`MPLL_LOCK`, `FSM_STATE`, `RTUNE_DONE`, `TX_CAL_CODE`, `STAT_CNT_*`) but this header does not define valid values, units, timing scales, or side effects.
- The header likely depends on the enclosing include guard and generator conventions outside this chunk. Neither the file prologue nor epilogue is visible here.
- Similar macro names appear in other ASIC version headers such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`. Cross-version consumers must include the ASIC-matched header because bit positions can differ; for example this chunk's `DPCSSYS_CR0_SUP_DIG_REFCLK_OVRD_IN` uses a wider `REF_CLK_RANGE` placement than older visible matches in `dpcs_3_1_4_sh_mask.h`.

## Risks

- Boundary risk: line 4769 is only the `_MASK` half of `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6`; its `__SHIFT` half is on line 4768 outside this chunk. Any chunk-only parser that expects paired shift/mask definitions will see an incomplete first register group.
- Boundary risk: line 7228 stops before `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2__RESERVED_15_3_MASK` on line 7229. The final visible register group is incomplete in this chunk.
- Generated-header drift risk: these macros must remain synchronized with the paired offset header and hardware register spec. A typo in a mask or shift compiles cleanly but can corrupt hardware programming at runtime.
- Reserved-bit risk: many macros expose `RESERVED_*` masks. Callers should avoid setting reserved bits unless the hardware programming sequence explicitly requires preserving or writing them.
- Width risk: most CR0 masks are written as `0x0000....L`, while UNIPHY reserved masks are `0xFFFFFFFFL`. Consumers that assume 16-bit fields throughout this area can mishandle the UNIPHY reserved registers.
- Variant risk: repeated MPLLA/MPLLB and PSTATE register patterns invite copy/paste mistakes in downstream code. The names are similar but not interchangeable.
- Semantic risk: this chunk provides bit positions but not value enumerations. Fields such as `FSM_STATE`, `TX_DATA_RATE`, `RTUNE_*`, `DTB_SEL`, and power/timer counters need external documentation or driver context for valid values.

## Unresolved Cross-Chunk References

- Previous chunk: the `dpcssys_dcio_dcio_uniphy2_dispdec` address block starts before line 4769, and this chunk begins with the mask for `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6` whose shift macro is outside this range.
- Next chunk: `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2` continues after line 7228 with its reserved-field mask, followed by additional lane 0 digital/analog register fields.
- Whole-file context: the include guard, generation metadata, and any file-level comments are outside this slice.
- Integration context: register access call sites are outside this header. This chunk alone cannot show which fields are read-only status, write-only override, self-clearing, or timing-sensitive.
