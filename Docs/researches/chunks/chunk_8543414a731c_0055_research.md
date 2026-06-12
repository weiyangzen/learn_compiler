# Chunk Research: chunk_8543414a731c_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 132021-134417

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header segment. It contains only C preprocessor constants and register-name comments for C20 PHY CR2 lane 2 fields. There are no functions, structs, enums, runtime variables, branches, loops, includes, or direct MMIO operations in this range.

The range starts inside `C20_PHY_CR2_LANE2_DIG_TX_PWRCTL_TX_CTL`, after that register's comment and shift definitions. It then covers TX digital status/calibration/statistics/clock-alignment/LBERT/FIFO fields, TX analog-transfer fields, ASIC RX override/mirror fields, RX power/VCO/CDR/DPLL/adaptation/statistics/IQC fields, and RX analog-transfer fields. It ends inside `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01`, before that register's remaining masks and before subsequent RX analog CREG definitions.

## APIs And Data Defined

The exported API is the generated macro namespace used by AMDGPU display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted field mask.

This slice contains 2,166 `#define` lines: 1,086 shift constants and 1,081 mask constants, plus trailing mask-only definitions at the start and an incomplete register at the end. There are 231 visible register-comment anchors.

Major visible register groups are:

- `C20_PHY_CR2_LANE2_DIG_TX_*`: TX power status, DCC IDAC offsets and DCC FSM status, statistic load/sample/count controls, comparator clock control, statistic stop, TX clock-alignment control/status, TX LBERT mode and pattern registers, TX level-calculation status, and TX FIFO control.
- `C20_PHY_CR2_LANE2_DIG_ANA_XF_TX_*`: analog TX override outputs, TX termination-code override and self-clear clock fields, TX analog DCC enable/config/calibration control/data fields, TX equalization override/status registers, analog status input/output fields, and TX analog CREG00-CREG05 plus CREG override fields.
- `C20_PHY_CR2_LANE2_DIG_ASIC_RX_*`: ASIC-facing RX override inputs, signal-detect and VCO override inputs, equalization override inputs 0-11, override output, ASIC input/output mirror registers, CDR VCO input, equalization ASIC input registers, and override miscellaneous fields.
- `C20_PHY_CR2_LANE2_DIG_RX_*`: RX p-state and power-up timing fields, RX control/status, VCO calibration controls/timers/status, RX LBERT control/error counters, CDR control/status, DPLL frequency and bounds, adaptation-control configuration/status/offset fields, slicer levels, DCC offsets, fast flags, SSM configuration/final code, RX statistic match/count/sample controls, and IQC reset/config/status.
- `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_*`: RX analog control and power override outputs, signal-detect calibration, VCO overrides, RX calibration fields, VDAC/DAC/DCC controls, AFE override inputs, scope/slicer/IQ/IQC controls, analog loopback/update/sample-select fields, RX termination-code override, RX analog status input/output, and the start of RX analog CREG00-CREG01.

Most fields are 16-bit PHY register fields. Common patterns include low-bit value fields with adjacent `*_OVRD_EN` bits, full-register `0xFFFFL` data fields, high-bit `RESERVED_*` masks, self-clear disable bits, calibration enable/complete/status fields, FSM state fields, and status mirrors named `*_STAT`, `*_STATUS`, `*_OUT`, or `*_IN`.

## Control Flow

There is no software control flow in this chunk. The ordering is generated hardware-register order: a `//REGISTER` comment is followed by all visible `__SHIFT` macros and then matching `_MASK` macros for that register.

The implied runtime use outside this header is:

1. Driver code selects a DCN 3.2.0 register address from the matching offset header.
2. Register helper macros combine that address with this chunk's shift/mask definitions.
3. Hardware programming sequences write override values, enable override bits, start calibration or statistic/LBERT collection, and poll status fields.
4. RX adaptation, CDR/DPLL/VCO calibration, IQC, slicer, DFE, signal-detect, and analog-transfer state are decoded through these constants.

Sequencing rules are implied by names such as `*_START`, `*_STOP`, `*_DONE`, `*_FSM_STATE`, `*_SELF_CLEAR_DISABLE`, `*_OVRD_EN`, and `*_UPDATE_EN`, but the actual ordering, delays, polling conditions, and access permissions are not encoded here.

## State And Side Effects

The macros themselves create no runtime state and have no side effects beyond defining preprocessor symbols.

When consumed by register-access code, the constants describe mutable lane 2 PHY state:

- TX state: power-state status, DCC offset override values, TX statistics counters, clock-alignment status, LBERT pattern injection, FIFO bypass/read pointer state, analog enable/reset/clock/serial/data controls, termination-code controls, DCC calibration values, equalization override values, and TX analog CREG controls.
- ASIC RX interface state: receiver requests, reset/data-rate controls, training/control override bits, signal-detect settings, VCO/CDR inputs, equalizer and DFE override values, ASIC mirror inputs/outputs, and miscellaneous override gates.
- RX digital state: p-state configuration, power-up timing, RX enable/request-disable flags, VCO calibration ranges and results, LBERT error counts, CDR loop controls and status, DPLL frequency bounds, adaptation configuration, ATT/VGA/CTLE/DFE tap status, slicer offsets, DCC IDAC offsets, fast flags, SSM state, statistics counters, and IQC adjustment status.
- RX analog-transfer state: analog power/control overrides, signal-detect calibration, VCO overrides, DAC/DCC calibration controls, AFE and slicer values, IQ/IQC bypass/data controls, loopback, termination code controls, analog status outputs, and analog CREG programming fields.

Some fields are likely writable controls, while others are read-only status mirrors or hardware-latched results. This header does not distinguish read-only, write-only, write-one-to-clear, self-clearing, sticky, or reserved access behavior.

## Dependencies

This `_sh_mask` header segment depends on the generated DCN 3.2.0 register-address contract, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, to map each field group to concrete MMIO addresses.

Runtime consumers depend on AMDGPU/DC register helper infrastructure that combines register offsets with these exact macro names. The semantic source of truth is the DCN 3.2.0/C20 PHY hardware register database or specification; this chunk only exposes bit positions and masks.

Neighboring chunks are required for complete register records because this line range starts after the beginning of `TX_PWRCTL_TX_CTL` and ends before the end of `RX_ANA_CREG01`.

## Risks And Invariants

- Boundary incompleteness: the opening lines are mask-only tails for `C20_PHY_CR2_LANE2_DIG_TX_PWRCTL_TX_CTL`; the comment and shift definitions are in the previous chunk.
- Boundary incompleteness: `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01` is incomplete at the end; later masks and following CREG registers continue in the next chunk.
- These generated constants are hardware ABI data. A wrong instance prefix, lane number, field name, shift, or mask can compile cleanly while reading or writing the wrong PHY bits.
- The namespace is highly repetitive across TX/RX, ASIC/analog-transfer, override/value/status, DFE tap indices, statistic counters, and adaptation configuration registers. Repetition should be treated as intentional hardware instance data, not deduplicated by hand.
- Value fields and matching `*_OVRD_EN` bits are common. Writing an override value without the enable bit, or leaving an override enable asserted unintentionally, can alter calibration, analog, CDR, DFE, signal-detect, or power behavior.
- Status-looking fields such as `*_DONE`, `*_ERR`, `*_FSM_STATE`, `*_STATUS`, `*_STAT`, `*_OUT`, and `*_IN` should not be assumed writable merely because masks exist.
- `RESERVED_*` masks appear throughout. Read-modify-write consumers should preserve reserved bits unless hardware documentation explicitly says otherwise.
- Calibration and training fields around DCC, VCO, CDR, DPLL, adaptation, IQC, signal detect, and LBERT likely require ordered writes and polling that are outside this header.

## Unresolved Cross-Chunk References

- The previous chunk contains the `C20_PHY_CR2_LANE2_DIG_TX_PWRCTL_TX_CTL` register comment and its shift definitions, including the fields whose masks open this range.
- The next chunk contains the rest of `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01` and subsequent lane 2 RX analog CREG fields.
- Earlier and later chunks are needed to compare lane 2 against adjacent CR2 lane/common blocks and to confirm whether the generated layouts intentionally mirror lane 0/lane 1 fields.
- `dcn_3_2_0_offset.h` is required to bind these masks/shifts to addresses and base indexes.
- Driver code outside this header is required to identify active call sites, legal enum values, reset values, polling loops, delay requirements, access permissions, and safe programming order for the C20 PHY CR2 lane 2 TX/RX controls.
