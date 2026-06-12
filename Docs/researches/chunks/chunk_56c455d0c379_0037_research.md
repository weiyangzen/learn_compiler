# Chunk Research: chunk_56c455d0c379_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 88897-91265

## Scope

This chunk is a generated-style AMD NBIO 6.1 shift/mask header slice. It defines C preprocessor constants for bit positions and bit masks for `DWC_E12MP_PHY_X4_NS_X4_2` PCIe/PHY lane registers.

The range is not a standalone header section. It starts at the final mask macro for `LANE1_DIG_ASIC_RX_ASIC_IN_0`, then covers a large contiguous portion of lane 1, switches to lane 2 at line 90417, and ends after the first three shift macros for `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`.

Major visible register groups include:

- Lane 1 ASIC RX input/output, RX EQ, CDR/VCO, TX and RX power-control states/timing, LBERT, RX VCO calibration, RX CDR/DPLL, adaptation control/status, RX statistic counters, digital analog override/status, and analog TX/RX control/measurement fields.
- Lane 2 ASIC lane/TX/RX override and ASIC input/output fields, TX/RX power-control states/timing, LBERT, RX VCO calibration, RX CDR/DPLL, and the beginning of RX adaptation configuration.

The requested range contains 2,369 lines: 219 register-comment lines, 1,076 `__SHIFT` macros, and 1,074 visible `_MASK` macros. The count imbalance is caused by chunk boundaries that split register definitions.

## APIs And Definitions

The API surface is entirely preprocessor constants. There are no C functions, structs, enums, typedefs, inline helpers, or executable statements in this range.

Each complete register block follows the generated convention:

- A comment line naming the register, such as `//DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_RX_CDR_CDR_CTL_0`.
- One `__FIELD__SHIFT` macro per bitfield.
- One matching `__FIELD_MASK` macro per bitfield.

The macros encode 16-bit register fields. Many masks are single-bit enables or status flags, while others describe packed multi-bit values such as power state, rate, width, equalizer gain, CTLE/DFE values, CDR counters, VCO load values, statistic counters, analog override codes, and adaptation thresholds.

Important visible API families are:

- `DIG_ASIC_*`: lane loopback, TX/RX override, ASIC-facing input/output, request/ack/valid/loss-of-signal, width/rate/pstate, RX EQ, and RX CDR/VCO controls.
- `DIG_TX_PWRCTL_*` and `DIG_RX_PWRCTL_*`: per-P-state power sequencing enables and timing fields for P0, P0S, P1, and P2.
- `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, and `DIG_RX_DPLL_*`: VCO calibration control/status, CDR gain/SSC controls, DPLL frequency values, and frequency bounds.
- `DIG_RX_ADPTCTL_*`: RX adaptation setup, CTLE/VGA/ATT/DFE controls, tap status fields, slicer offsets, reset controls, and adaptation status.
- `DIG_RX_STAT_*`: match controls, statistic controls, sample/counter fields, and calibration comparison clock control.
- `DIG_ANA_*` and `ANA_*`: digital-to-analog override outputs and analog TX/RX control/status/measurement fields.

## Control Flow

There is no runtime control flow. The only ordering is generated register-map ordering:

1. Complete the lane 1 `DIG_ASIC_RX_ASIC_IN_0` field list with the final reserved mask.
2. Continue through lane 1 digital ASIC, power, RX calibration, RX adaptation, statistics, digital analog override/status, and analog TX/RX registers.
3. Start lane 2 at `DIG_ASIC_LANE_OVRD_IN`.
4. Proceed through lane 2 digital ASIC, TX/RX power, RX calibration, CDR/DPLL, and RX adaptation configuration through part of `ADPT_CFG_8`.

Consumers use these constants indirectly through register-access macros or helpers. Typical code combines an address macro from `nbio_6_1_offset.h` or an SMN macro from `nbio_6_1_smn.h` with this file's `*_SHIFT` and `*_MASK` constants to pack, update, or extract hardware bitfields.

## State And Data Model

This chunk defines immutable compile-time metadata only. It performs no memory access and has no local state.

The represented state is hardware state in NBIO PHY lane registers:

- Link/lane control state: reset, invert, data enable, low-power detect, request/ack, pstate, rate, width, loopback, and enable bits.
- TX state: P-state analog reference/clock/reset/serial/data enables, RX detect permission, TX power-up timing, LBERT mode/trigger, termination/equalization/boost override values, and analog bus/test controls.
- RX state: P-state analog/digital clocking, AFE/DFE adaptation enables, VCO calibration, loss-of-signal, CDR/DPLL parameters, equalizer settings, CTLE/VGA/ATT/DFE adaptation thresholds and statuses, slicer controls, and statistic counters.
- Analog/test state: override-select bits, ATB measurement selectors, calibration muxes, DAC controls, regulator/reference selections, and status fields.

Because these are only shift and mask definitions, they must stay aligned with matching register address/default definitions. A correct mask with a wrong address macro, or a correct address with a wrong field macro, would still compile but program the wrong hardware bits.

## Dependencies

Directly visible dependencies are naming and generated-header conventions rather than C symbol dependencies.

Practical consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, which includes `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, which includes the same NBIO 6.1 offset and shift/mask headers.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` and `vega12_inc.h`, which include the NBIO 6.1 generated offset and shift/mask headers for powerplay code.
- Sibling generated headers: `nbio_6_1_offset.h` for register offsets, `nbio_6_1_smn.h` for SMN names/addresses, and `nbio_6_1_default.h` for reset/default values matching many of these register names.

The macros depend on exact token spelling. AMDGPU helper macros and register-table code often derive `SHIFT` and `MASK` symbol names from a register/field token pair, so the long `DWC_E12MP_PHY_X4_NS_X4_2_LANE*...` prefixes and suffix conventions are part of the API.

## Risks And Invariants

- Boundary incompleteness: line 88897 is only `LANE1_DIG_ASIC_RX_ASIC_IN_0__RESERVED_15_15_MASK`; that register's comment, shifts, and earlier masks are before the requested range.
- Boundary continuation: line 91265 ends inside `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`; later shifts and all masks for that register are after the requested range.
- Generated map fidelity is the main invariant. Bit positions and masks must match the ASIC register database exactly; a one-bit error could alter link training, power sequencing, calibration, or analog override behavior.
- Shift/mask pairs must remain coherent. For complete fields, the mask width and shift imply the valid packed value range; consumers may rely on this for `REG_SET_FIELD`-style operations.
- Reserved fields are explicitly named and masked. Code should avoid writing arbitrary values through reserved masks unless the hardware programming sequence requires preserving or setting documented reset values.
- Lane numbering is semantically significant. Lane 1 and lane 2 blocks have similar field layouts, so copy/paste or generation errors can compile while targeting the wrong lane.
- Some field names use lowercase analog-register names, such as `rx_slicer_ctrl_o_reg`, while most are uppercase. Consumers that construct macro names must preserve exact case.
- The `L` suffix on masks is part of the generated style. The values are 16-bit here, but callers should continue using established AMDGPU bitfield helpers rather than ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- The beginning of `DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_ASIC_RX_ASIC_IN_0` is before line 88897. This chunk only sees its final reserved mask.
- The rest of `DWC_E12MP_PHY_X4_NS_X4_2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` is after line 91265, including `DFE4_MU`, `DFE5_MU`, reserved shift, and all masks.
- The remainder of lane 2 adaptation/status/statistic/analog definitions continues after this chunk.
- Earlier lane 1 definitions before `RX_ASIC_IN_0` are outside this chunk, as are any lane 0 or common PHY definitions needed for a full per-PHY comparison.
- Register offsets, SMN addresses, and default values for these field macros are not present in this chunk; they must be resolved through `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, `nbio_6_1_default.h`, or adjacent generated chunks.
- Runtime programming sequences that interpret these fields are outside this header slice, primarily in AMDGPU NBIO, virtualization, and power-management code.
