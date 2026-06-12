# Chunk Research: chunk_ff2a64f4ba83_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 120791-123343

## Scope

This chunk is a generated-style hardware register field header section for AMD DPCS 4.2.3 `C20_PHY_CR1` lane registers. It contains only preprocessor constants and register comment markers. There are no functions, structs, enums, storage objects, inline helpers, conditional compilation blocks, or executable statements in this requested range.

The visible range contains 2,121 `#define` lines and 432 register comment markers. Every visible define is a `__SHIFT` constant; no `_MASK` constants appear inside this line range. The range is split across hardware register boundaries: it starts with the final visible field of `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN` and ends in the middle of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`.

## APIs And Data Defined

The exported API is the generated macro naming convention:

- `C20_PHY_CR1_LANE<n>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a named field within a DPCS lane register.
- Register comment markers such as `//C20_PHY_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0` group the following field macros by hardware register.

Major register families visible in this chunk:

- `LANE1_DIG_ANA_XF_TX`: tail of TX analog DCC calibration control, TX EQ override/status outputs, TX analog status, and TX analog control registers `CREG00` through `CREG05` plus override control registers.
- `LANE1_DIG_ASIC_RX`: RX ASIC override inputs, ASIC input mirrors, EQ override fields, RX output/status fields, and miscellaneous override groups.
- `LANE1_DIG_RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, `RX_DPLL`, `RX_LBERT`: RX power-state configuration, power-up timers, status, VCO calibration controls/status, CDR controls/status, DPLL frequency bounds, and LBERT controls/error reporting.
- `LANE1_DIG_RX_ADPTCTL`: RX adaptation configuration, reset, ATT/VGA/CTLE/DFE status, DFE data/error/bypass VDAC offsets, slicer controls, RX DCC IDAC offsets, fast flags, saturation limits, and SSM configuration/final-code fields.
- `LANE1_DIG_RX_STAT` and `RX_IQC`: RX pattern/statistic match controls, sample/stat counters, load values, stop controls, calibration-comparator clock control, IQC reset/config/status fields, and extended load values.
- `LANE1_DIG_ANA_XF_RX`: RX analog override outputs, power overrides, signal-detect calibration, VCO overrides, calibration DAC controls, AFE override inputs, scope/slicer/IQ/IQC controls, loopback/update/sample controls, termination-code overrides, RX analog status inputs/outputs, and RX analog control registers `CREG00` through `CREG11` plus override registers.
- `LANE2_DIG_ASIC_LANE` and `LANE2_DIG_ASIC_TX`: start of lane 2 ASIC-facing lane and TX override/input/output field maps, including loopback, TX request/P-state/rate/width/data/clock/reset/cursor/control overrides, ASIC input mirrors, TX ACK output, and TX misc overrides.
- `LANE2_DIG_TX_*`: lane 2 TX power-state configuration, power-up timers, control/status, DCC offset/status, statistic counters, clock-align controls/status, LBERT pattern/control registers, level calculation status, and FIFO control.
- `LANE2_DIG_ANA_XF_TX`: lane 2 TX analog override outputs, termination-code overrides, DCC enables/config/calibration controls/data, TX EQ override/status outputs, and TX analog control registers matching the lane 1 TX analog pattern.
- `LANE2_DIG_ASIC_RX`, `LANE2_DIG_RX_*`, and `LANE2_DIG_ANA_XF_RX` beginning: lane 2 RX ASIC override/input/output maps, RX power/VCO/CDR/DPLL/adaptation/stat/IQC fields, and the start of RX analog override output/power override fields.

Most registers are 16-bit field maps. Fields include single-bit enables, override-enable bits, status bits, sticky/done flags, reset/request/data-enable controls, reserved ranges, and multi-bit values for rates, widths, P-states, cursor levels, EQ/adaptation settings, VCO/CDR/DPLL tuning, DCC calibration/offsets, timers, counters, SSM state, slicer levels, IQC settings, and analog control codes.

## Control Flow

There is no runtime control flow in this chunk. The file section has no branches, loops, calls, register access helpers, or sequencing logic.

The only ordering is generated register-map order:

1. Finish the lane 1 TX analog DCC calibration field group and continue through lane 1 TX analog status/control field definitions.
2. Define lane 1 RX ASIC override/input/output field maps.
3. Define lane 1 RX digital power, VCO calibration, LBERT, CDR, DPLL, adaptation, statistic, IQC, and analog-interface field maps.
4. Transition to lane 2 and define lane/ASIC TX, TX power/DCC/stat/clock-align/LBERT/FIFO, and TX analog-interface field maps.
5. Continue into lane 2 RX ASIC, RX digital power/calibration/adaptation/stat/IQC, and begin RX analog-interface field maps.

Any real programming order, polling loop, reset delay, read-modify-write operation, or write-one-to-clear behavior is external to this header and must be supplied by consumers and hardware documentation.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate software state, acquire locks, or emit executable code.

The constants indirectly affect hardware state when consumers combine them with register offsets and register access helpers. The represented fields can control or observe:

- TX/RX lane resets, requests, acknowledgements, data enables, low-power detect, P-states, rates, widths, inversion, loopback, and transceiver/termination behavior.
- TX analog clocking, PLL clock enables, serial/data enables, VCM hold, voltage regulator bypass/fast-start/bleeder controls, RX detect, EQ cursor settings, DCC calibration controls, IBOOST/RBOOST, and termination-code overrides.
- RX power sequencing, clock/CDR/deserializer/AFE enables, VCO calibration, CDR tracking/load controls, DPLL frequency bounds, signal-detect calibration, and analog override/status surfaces.
- RX adaptation and equalization state, including ATT/VGA/CTLE/DFE tap values, DFE offsets, slicer controls, DCC IDAC offsets, fast flags, SSM state, statistic counters, pattern matching, and IQC controls.

Incorrect shift values or incorrect use of these constants would normally compile but could target the wrong hardware bit. Likely failure modes include broken link bring-up, stuck RX/TX power state transitions, incorrect EQ/adaptation, invalid calibration codes, failed signal detect, bad CDR/VCO tuning, or accidental writes to reserved bits.

## Dependencies

Visible and inferred dependencies:

- This header supplies field bit positions only for this range. Corresponding register offsets and instance/base-address definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Consumers in the AMDGPU/display stack are expected to pair these `__SHIFT` macros with register offsets and generated or adjacent mask definitions through register access helpers.
- The field names imply an external hardware register database or generator. This chunk provides names and bit offsets, but not reset values, access permissions, legal encoded values, side effects, sticky semantics, or timing requirements.
- Lane consistency depends on adjacent generated sections. Lane 1 and lane 2 contain many mirrored TX/RX field groups; this chunk can show the visible repetition but cannot validate all corresponding fields across the full file.
- Correct behavior depends on external code that knows whether a register is read-only, write-only, read/write, self-clearing, write-one-to-clear, reserved-preserving, or safe for full-register writes.

## Risks And Invariants

- Boundary risk: line 120791 is the second field of `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN`; the `VAL` shift and register marker are immediately before the requested range.
- Boundary risk: line 123343 ends after `RX_ANA_CLK_EN_OVRD_EN` in `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`; remaining fields for CDR, deserializer, and bleeder controls continue after this chunk.
- This exact range contains only `__SHIFT` constants. If masks are needed, they must be resolved outside this line range or from the generated header structure elsewhere.
- Override value and override-enable fields are often adjacent. Confusing the value bit with the enable bit can silently leave hardware in normal mode or force an unintended analog/digital override.
- Reserved fields are named and shifted. Callers should preserve reserved bits unless the hardware programming guide explicitly allows writing fixed values.
- Multi-bit fields such as rate, width, P-state, cursor level, CDR/VCO/DPLL values, DFE/CTLE/VGA/ATT settings, timers, counters, pattern masks, and analog control codes require caller-side range checks before shifting. These macros do not enforce field width or legal encodings.
- Repeated lane 1/lane 2 and TX/RX naming patterns are easy to misuse in handwritten code. A macro with a plausible name can still address the wrong lane, direction, or data path.

## Unresolved Cross-Chunk References

- The full `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN` register definition begins before line 120791.
- The rest of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0` and following lane 2 RX analog-interface registers continue after line 123343.
- Earlier lane 1 TX ASIC/power/DCC/stat/clock-align/LBERT/FIFO and earlier TX analog override fields are outside this chunk.
- Later lane 2 RX analog calibration/control/status/register fields are outside this chunk.
- Register offsets, masks, base addresses, include guards, generation provenance, reset values, legal value tables, and MMIO access sequences are not visible in this requested range.
