# Chunk Research: chunk_eb327814c072_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 91121-93520

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR1 PHY/register fields. It contains only C preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped under register-name comments. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts at `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_6`, after the preceding lane 2 RX statistic counters, and ends inside `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` after its first three shift macros. It contains 221 register comment groups and 2,179 `#define` directives.

Visible register families cover the tail of CR1 lane 2 RX statistics and analog TX/RX controls, the beginning and most of CR1 lane 3 ASIC/TX power/RX statistics/analog TX controls, CR1 RAW common PLL/AON/power-management registers, and the first CR1 RAWLANE0 PCS transmit override/input fields.

## APIs And Data Defined

- The public API surface is the generated macro namespace `DPCSSYS_CR1_*__<FIELD>__SHIFT` and `DPCSSYS_CR1_*__<FIELD>_MASK`.
- Each register group exposes bit positions and masks for a 16-bit-looking DPCSSYS/DPCS indexed register. Most masks use `0x....L`, with full-width fields using `0xFFFFL`.
- These macros are consumed through token-pasting register helpers together with generated offset constants, typically `ixDPCSSYS_*` definitions from DPCS offset headers.
- Reserved fields are explicitly named, for example `RESERVED_15_6`, `RESERVED_15_15`, or plain `RESERVED`. They are part of the generated bit layout and should not be treated as usable feature controls.

Major visible groups:

- Lane 2 RX statistic tail: `STAT_CNT_6`, calibration comparator clock controls, pattern match controls `MATCH_CTL2` through `MATCH_CTL5`, sample-count delay/disable control, and statistic stop control.
- Lane 2 digital MPHY/RX/analog overrides: PWM polarity and stable-count fields, RX low-speed termination count, TX analog override enable/data-rate/clock/reset controls, TX termination-code overrides, TX equalization/pre/post/leg-pull controls, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/signal-change controls, analog status, RX termination, MPHY, signal-detect, and TX DCC/DAC override fields.
- Lane 2 analog register views: TX measurement, power, alternate bus, ATB, DCC DAC/control, termination, override clock, misc, mux, VREG, reserved registers, and RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB/VDAC/VREG controls.
- Lane 3 digital ASIC and TX/RX controls: lane override inputs, TX override input groups 0-5, TX override outputs, ASIC in/out observation fields, TX power-state fields for P0/P0S/P1/P2, TX power-up timers, DCC CR bank and DAC controls, TX clock alignment, LBERT, RX statistic load/mask/match/control/sample/counter fields, and analog TX override/equalization/status/DCC fields.
- Lane 3 analog TX register views: measurement, power, alternate bus, ATB, DCC, termination, override clock, misc, mux, VREG, and reserved fields.
- CR1 RAW common controls: common control bits, MPLLA/MPLLB override, bandwidth, and spread-spectrum controls, lane FSM extension, MPLL state control, TX calibration code, SRAM init state, OCLA, supervisor analog override, PCS/FW ID codes, AON RTUNE values for RX/TXDN/TXUP indices 0-7, SRAM bitline config, power-gating override in/out, supervisor override in, VREF status, reset/request handshake override and ASIC in/out observation, reference-range override, and miscellaneous AON configuration.
- CR1 RAWLANE0 PCS transmit start: `XF_TX_OVRD_IN`, `XF_TX_OVRD_IN_1`, and the first visible shift macros for `XF_TX_PCS_IN`.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants used by later C code to form field updates against hardware registers.

The usual consuming flow is:

1. A DCN 4.1.0 implementation includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h`.
2. Register macros or tables select an address/index macro such as `ixDPCSSYS_CR1_RAWCMN_DIG_MPLLA_OVRD_IN` from a DPCS offset header.
3. Field update helpers combine the register address with `__SHIFT` and `_MASK` macros from this header to pack, mask, read, or update specific bitfields.
4. The resulting MMIO or indexed-register operation programs link PHY, lane power, PLL, calibration, status, or diagnostic state.

Incorrect values here alter behavior indirectly. A wrong shift can place a value in the wrong field; a wrong mask can preserve, clear, or overwrite unrelated bits; and a wrong register/field prefix can make token-pasting consumers fail to compile or silently address the wrong field.

## State And Data Effects

- This chunk does not mutate software state by itself.
- Its constants describe mutable hardware state for DPCSSYS CR1 lane and common PHY blocks.
- Lane 2 and lane 3 fields affect or observe TX/RX analog enablement, reset, data-rate selection, power state, RX statistics, pattern matching, calibration, equalization, termination, DCC/DAC controls, signal detect, CDR/VCO, squelch, VREG, and diagnostic/ATB paths.
- RAW common fields affect or observe MPLLA/MPLLB force/bandwidth/SSC controls, reference-clock controls, SRAM initialization/bitline settings, power-gating and isolation overrides, VREF calibration done state, reset/request handshakes, reference-range override, and resistor tuning values.
- Many `*_OVRD_EN` fields gate corresponding `*_OVRD_VAL` fields. The macros do not enforce those relationships; consuming code must program value and enable bits coherently.
- Counter and status fields such as `STAT_CNT_*`, `SMPL_CNT1_DONE`, `*_ASIC_IN/OUT`, `VREF_CAL_DONE`, and ID-code fields are likely read/observe paths, while override and control fields are likely write/update paths. The header itself does not encode access permissions.

## Dependencies

- Direct DCN 4.1.0 include sites found in this tree are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and DCN 4.0.1 GPIO factory/translate files.
- This shift/mask header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` for ordinary DCN register offsets.
- The DPCSSYS CR1 register names visible here correspond to indexed DPCS offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, for example `ixDPCSSYS_CR1_LANE3_DIG_ASIC_LANE_OVRD_IN`, `ixDPCSSYS_CR1_RAWCMN_DIG_MPLLA_OVRD_IN`, and `ixDPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`.
- Runtime use depends on AMD display register helper infrastructure such as generated register-list macros, token-pasting `REG_FIELD`/field-update patterns, and the DC/DMUB/IRQ/clock/GPIO code that chooses which registers to access.
- Semantic validation depends on the hardware register database or generator that produced this header; the chunk alone provides names, shifts, and masks, not reset values, access type, programming sequences, or timing requirements.

## Risks And Invariants

- Numeric fidelity is the core invariant. These generated constants are hardware ABI data, so even a one-bit shift or mask change can silently corrupt PHY programming.
- Every field normally appears as a `__SHIFT` macro and a matching `_MASK` macro. The final register group is intentionally incomplete in this chunk because later `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` shift and mask macros continue after line 93520.
- Register-family prefixes encode topology. Confusing `LANE2`, `LANE3`, `RAWCMN`, or `RAWLANE0`, or confusing CR1 with another CR instance, can compile if similarly named macros exist but address the wrong lane or common block.
- Reserved masks should be preserved by read-modify-write users unless hardware documentation explicitly says otherwise. Some reserved fields occupy high bits or gaps between live controls.
- Override controls are risk-sensitive. Fields named `*_OVRD_EN`, reset override, power override, PLL force override, isolation override, RX/TX power controls, and DCC/DAC settings can affect link bring-up, power sequencing, calibration, and signal integrity.
- Status/counter fields and control fields share the same macro style. Consumers must know from external register semantics whether a field is read-only, write-one, self-clearing, sticky, or ordinary read/write.
- The file is generated and extremely large. Manual edits are brittle and may be overwritten or diverge from offset headers and silicon documentation.

## Unresolved Cross-Chunk References

- Lines before 91121 contain earlier `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_*` groups and the beginning of lane 2 RX statistic programming context.
- Lines after 93520 contain the remainder of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`, including additional shift macros and all corresponding masks, plus later RAWLANE0/other PHY fields.
- Offset/address definitions are outside this chunk. For the DPCSSYS names here, indexed offsets appear in DPCS offset headers rather than in this shift/mask slice.
- Runtime programming sequences for MPLL, TX/RX lane power, DCC/DAC calibration, RX statistics, signal detect, VREF, RTUNE, and power-gating overrides are implemented outside this header.
- The generator source and hardware database that define access permissions, reset values, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.
