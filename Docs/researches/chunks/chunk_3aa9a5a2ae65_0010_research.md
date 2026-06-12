# Chunk Research: chunk_3aa9a5a2ae65_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 21881-24321

## Scope

This chunk is a contiguous slice of the generated DPCS 4.2.3 register shift/mask header. It contains only preprocessor definitions and register-section comments; there are no functions, types, variables, loops, branches, or executable statements.

The requested range covers 288 distinct register-name groups, with 1150 `__SHIFT` definitions and 1018 `_MASK` definitions. The first line is already inside `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`, and the last line is inside `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, so both boundary register groups are incomplete in this chunk.

## APIs And Data Contract

The exported API is a set of C preprocessor constants following the generated AMD register-field naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field in a DPCS register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

These constants are consumed with matching register-address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`. The concrete DCN 3.1.6 resource file includes both headers at `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c:80` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c:81`.

Major register families in this chunk:

- `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT` and `DPCSSYS_CR0_LANEX_DIG_RX_DPLL_*`: receive clock-data-recovery status, DPLL frequency value, and upper/lower frequency-bound controls.
- `DPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration, reset, ATT/VGA/CTLE/DFE tap status, slicer levels, DAC control selectors, and CR bank address/data access.
- `DPCSSYS_CR0_LANEX_DIG_RX_STAT_*`: RX statistic comparator/match controls, statistic counter controls, sample counts, and counter value fields.
- `DPCSSYS_CR0_LANEX_DIG_MPHY_*`: MPHY RX PWM and termination/clock-stability fields.
- `DPCSSYS_CR0_LANEX_DIG_ANA_*` and `DPCSSYS_CR0_LANEX_ANA_*`: digital-facing analog override outputs/status plus analog TX/RX controls for power, termination, equalization, DCC, VCO, calibration, slicer, ATB, and reserved fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_*`: raw-lane PCS cross-interface TX/RX override, PCS input/output, ATE, equalization, lane-number, adaptation, and termination-control fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*`: lane FSM override/status, fast calibration/adaptation timing, flags, lock, OCLA, DCC status, and IQ phase offset fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*`: lane interrupt request, clear, and mask fields for RX/TX reset/request/rate/pstate/adaptation, lane mode, phase-2 calibration, loopback, and DCC demand events.
- `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`: PMA cross-interface lane/supervisor/TX/RX/MPHY override and PMA input/output fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANEX_DIG_RX_CTL_*`: TX/RX FSM, clock, data-enable override, LOS mask, continuous-status, and OCLA fields.
- `DPCSSYS_CR1_SUP_DIG_*`: CR1 supervisor ID, reference-clock override, MPLLA/MPLLB divided and HDMI clock override, MPLL A/B override programming, SSC peak/stepsize, fractional-N quotient/remainder/denominator, charge pump override, supervisor override input, prescaler override, and the beginning of supervisor override output.

## Control Flow

There is no local control flow. Compile-time users include this header so the preprocessor can substitute field shifts and masks into AMD display register-access helpers.

The implied runtime flow is external to this file:

1. Driver code selects a DPCS register address from `dpcs_4_2_3_offset.h`.
2. It uses this header's `__SHIFT` and `_MASK` constants to pack, update, or decode register fields.
3. Hardware state changes through memory-mapped or indirect DPCS register reads/writes performed by display-driver code, not by this header.

## State And Semantics

This chunk describes hardware register layout, not program-owned state.

Important state surfaces visible here include RX CDR/DPLL state, RX adaptation algorithm parameters and completion/status bits, analog TX/RX override and calibration state, raw-lane PCS/PMA handoff fields, lane FSM fast-path calibration timing, IRQ latch/clear/mask state, TX/RX control status, and CR1 supervisor/MPLL clocking state.

Most groups are 16-bit-style register layouts with masks ending in `L`, including many `RESERVED_*` fields. Single-bit enables and acknowledgements are mixed with multi-bit packed fields such as DFE tap codes, CTLE/VGA/ATT control values, MPLL multipliers, SSC peak/stepsize fragments, fractional-N fields, and IRQ mask bits. Some fields are readback/status-oriented by name (`*_STATUS`, `*_OUT`, `*_ACK`, `*_DONE`, `*_STATE`, `*_CURRENT`), while others are write/control-oriented (`*_OVRD_IN`, `*_OVRD_OUT`, `*_EN`, `*_CLR`, `*_REQ`), but read/write direction and latching behavior are not encoded in the macros themselves.

## Dependencies

Visible dependencies and consumers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` supplies matching `ixDPCSSYS_*` register addresses, for example `ixDPCSSYS_CR0_LANEX_DIG_RX_DPLL_FREQ`, `ixDPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header with the matching offset header.
- Common AMD display register access macros and generated register tables depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Hardware register generator input or DPCS specification is needed for legal values, reset values, side effects, and programming order.
- Adjacent chunks of this same header are needed to complete the boundary groups and the broader DPCS register map.

## Risks And Edge Cases

- This is generated hardware ABI data. A wrong shift or mask compiles normally but can silently program or decode the wrong hardware bits.
- The chunk starts at line 21881 after the `PHUG_VALUE` and `FRUG_VALUE` shifts for `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`; a per-register summary must merge lines 21878-21880 from the previous chunk.
- The chunk ends at line 24321 after only the first six shifts for `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`; the remaining shifts and all masks are outside this range.
- Many groups include `RESERVED_*` masks. Callers should preserve reserved bits unless hardware documentation says otherwise.
- IRQ groups include separate request/status, clear, and mask registers with similar field names. Mixing `_IRQ`, `_IRQ_CLR`, and `_IRQ_MASK` constants would produce valid C but incorrect interrupt behavior.
- Override groups often use paired value and enable fields. Setting an override value without its enable, or enabling an override with stale value bits, is a plausible caller-side bug not prevented by these macros.
- Repeated MPLLA/MPLLB layouts and RAWLANE TX/RX layouts are mechanically similar. Copy/paste mistakes between A/B PLLs, TX/RX paths, or input/output override registers would be hard to catch at compile time.

## Unresolved Cross-Chunk References

- Lines before 21881 contain the comment and earlier shift fields for `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`.
- Lines after 24321 contain the rest of `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, including `BG_*`, `REF_CLK_ACK`, reserved shifts, and masks.
- Earlier chunks contain the preceding RX LBERT/CDR control groups that explain the setup path leading into this chunk's CDR status and DPLL fields.
- Later chunks contain the rest of the CR1 supervisor block, including level override, debug, ASIC input, status, and any remaining PLL/supervisor fields.
- Runtime programming order, legal field values, reset values, and side effects must be resolved from DPCS hardware documentation and the display driver code that uses these generated constants.
