# Chunk Research: chunk_4cda12461937_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 11945-14322

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice. It contains preprocessor constants for hardware register bit fields, not executable C. The visible API is a sequence of `#define` macros whose names encode the DPCS block, register, field name, and whether the value is a `__SHIFT` or `_MASK` constant.

The range starts inside `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2`: the first four shift fields for that register are before this chunk, while the later shift fields and all masks are visible here. It ends inside `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`: only that register's shift macros are visible, and its masks continue after this line range.

## APIs And Data Defined

- Defines 2,125 macros in this range: 1,063 `__SHIFT` macros and 1,062 `_MASK` macros. The shift/mask count differs because of the partial `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` block at the end.
- Covers 254 register prefixes from `#define` names. Of those, 253 have visible register comment headers in this range; `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` is a boundary continuation from the previous chunk.
- Defines the trailing part of lane 2 analog RX control. This includes the visible `PWR_CTRL2` fields for loopback, fast-start, DFE, deserializer, and reserved bits, followed by full lane 2 RX squelch, calibration mux, ATB register-reference, ATB measurement/force, and reserved register fields.
- Defines lane 3 ASIC digital interface fields for lane loopback, ACJTAG, TX override inputs, TX override outputs, RX override outputs, TX/RX ASIC-side inputs and outputs, and secondary TX override outputs. Fields include request, power state, rate, width, MPLL selection, data enable, reset, clock-ready, detect-RX request, invert, low-power detect, HDMI/MPHY mode, TX cursor values, async controls, VREG bypass, ACK/status, and serial/parallel loopback controls.
- Defines lane 3 TX power-control and calibration support fields. These include `TX_PSTATE_P0`, `P0S`, `P1`, and `P2` controls, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock-alignment control, and LBERT enable/mode fields.
- Defines lane 3 RX statistic and matcher fields. These include load/data masks, match controls, statistic controls, sample/count registers, calibration-comparator clock control, additional match/stat controls, and statistic stop control.
- Defines lane 3 digital-to-analog and analog TX fields. These cover digital analog TX override outputs, TX termination-code overrides, TX EQ override outputs, analog status, DCC DAC override outputs, measurement overrides, TX power overrides, alternate bus/ATB controls, DCC DAC/control registers, termination-code controls, override clock controls, TX miscellaneous fields, and reserved analog TX placeholders.
- Defines RAW common (`RAWCMN`) fields for common digital control, MPLLA/MPLLB override inputs, bandwidth and spread-spectrum override controls, lane FSM extended operation, common control 1, MPLL state control, TX calibration code, SRAM init done, OCLA, supervisor analog override, PCS/FW ID codes, AON common RX/TXDN/TXUP RTUNE values for indexes 0-7, SRAM bitline config, power-gate/supervisor/resource overrides, VREF stats, reference-range override, and miscellaneous configuration.
- Defines RAW lane 0 PCS transfer fields for TX/RX override inputs, PCS inputs/outputs, RX adaptation acknowledgements and figure-of-merit, directed TX pre/main/post cursor values, lane number, ATE override inputs, RX EQ delta/IQ overrides, TX/RX termination controls, RX phase-2 calibration, and extra RX EQ override inputs.
- Defines RAW lane 0 FSM fields for override control, memory/status monitors, fast-path RX startup/adaptation/AFE/DFE/bypass/reference/IQ calibration timing, fast supervisor and TX common-mode/RXDET timing, RX power-up/VCO wait/VCO calibration, common-calibration MPLL status, continuous calibration/adaptation timing, aggregate fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flags, RCAL status, and RX IQ phase offset.
- Defines RAW lane 0 interrupt-control fields for RX reset/request/rate/pstate/adaptation IRQs, corresponding clear registers, IRQ mask registers, lane transceiver mode IRQs, RX phase-2 calibration IRQs, lane loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs plus clears.
- Defines RAW lane 0 PMA transfer fields for lane override in/out, supervisor override/PMA inputs, TX/RX PMA override and PMA input fields, lane RTUNE control, MPHY override in/out, and RX adaptation override output.
- Begins RAW lane 0 TX control with `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` shift fields for MPLL-off wait time and whether RX detection is allowed in TX power states P2, P1, P0S, and P0.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are consumed by AMDGPU display/DPCS register access code.

The implicit runtime flow is external:

1. Driver code selects the DPCS 4.2.2 register table for an ASIC/display PHY instance.
2. Companion address macros identify a target MMIO register.
3. Register helper macros use these `__SHIFT` and `_MASK` values to pack field values into writes or extract fields from reads.
4. Hardware responds by changing lane TX/RX state, common PLL state, analog/PMA tuning, calibration state, interrupt state, or diagnostic/status outputs.

Because this file only contains constants, the ordering of the blocks here is organizational rather than an executable sequence.

## State And Data Effects

- This chunk declares no storage, functions, structs, or enums, and it mutates no C state directly.
- The constants indirectly affect MMIO state when included by driver code. Incorrect masks or shifts would route field values into wrong hardware bits while still compiling normally.
- Many fields are override/value pairs, usually following the pattern `<FIELD>` plus `<FIELD>_OVRD_EN` or `<FIELD>_OVRD_VAL` plus `<FIELD>_OVRD_EN`. Runtime callers must set the enable bit consistently with the intended override value.
- Several blocks expose status/ack/clear semantics by name, including TX/RX ACK, detect-RX result, RX adaptation status, DCC DAC ACK, IRQ clear bits, calibration status, and continuous calibration/adaptation status. Consumers must preserve hardware-specific read/clear/write-one semantics defined outside this header.
- Repeated timing/count fields are width-sensitive. Examples include TX power-up timing, RX statistic counters, FSM fast timing controls, IRQ masks, LOS-related IRQ state, MPHY override fields, and TX FSM RX-detect allow bits.
- Lane-instance naming is significant. `LANE2` fields are analog RX lane 2 fields, `LANE3` fields are lane 3 digital/analog TX/RX fields, and `RAWLANE0` fields target raw lane 0. Similar field layouts across lanes should not be treated as interchangeable without the matching address macro.

## Dependencies

- Depends on companion DPCS 4.2.2 register address headers that provide offsets for the register names shown in the comments and macro prefixes.
- Depends on AMDGPU/DC register access helpers that combine offsets, masks, and shifts, such as generated `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent call-site macros.
- Depends on the generated AMD hardware register database. This file does not encode legal enum values, reset values, access permissions, or side effects.
- Depends on the naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; consumers rely on those generated names matching address/register lists and field programming tables.
- Cross-file users must understand the DPCS domains represented here: lane analog RX calibration and ATB controls, ASIC lane interfaces, TX power/calibration, RX statistic capture, analog TX controls, common MPLL/AON controls, PCS/PMA transfer interfaces, FSM timing/status, and lane interrupt controls.

## Risks And Invariants

- Manual edits are high risk. These macros are hardware ABI data, and most mistakes compile cleanly while causing silent MMIO misprogramming.
- Each complete field should have a matching `__SHIFT` and `_MASK`. This chunk intentionally violates full local pairing at both boundaries: the first visible register has missing earlier shifts from the previous chunk, and the last visible register has masks in the next chunk.
- Reserved and `NC*` masks must remain reserved. Using those fields in normal programming can set undocumented hardware bits.
- Override enable bits must not be confused with override values. A value mask without its corresponding enable may have no effect; an enable bit with a stale value may force unintended PHY behavior.
- Analog, PMA, MPLL, DCC, RTUNE, VBOOST, IBOOST, termination, EQ, loopback, and RX adaptation fields are electrically sensitive. Bad values can destabilize link bring-up, calibration, or signal integrity.
- IRQ clear and mask fields are behaviorally sensitive. Writing the wrong clear/mask bit can drop lane events or leave interrupt sources asserted.
- Counter/timing fields use fixed masks that imply limited bit widths. Callers must clamp or validate values before packing them into these fields.
- Repetition across lane/common/raw-lane blocks should stay generator-synchronized unless the hardware database intentionally diverges layouts.

## Unresolved Cross-Chunk References

- Lines before 11945 contain the `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` comment and its first shift macros: `ovrd_dfe_en`, `dfe_en_reg`, `ovrd_deserial_en`, `deserial_en_reg`, and `ovrd_loopback_en`.
- Lines after 14322 contain the masks for `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, including `TX_WAIT_MPLL_OFF_TIME`, `TX_P2_ALLOW_RXDET`, `TX_P1_ALLOW_RXDET`, `TX_P0S_ALLOW_RXDET`, `TX_P0_ALLOW_RXDET`, and `RESERVED_15_11`. The next `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_CLK_CTL` block also begins after this range.
- Companion register offset definitions are outside this chunk, so this report cannot map these field names to concrete MMIO addresses.
- Driver call sites are outside this chunk, so exact programming sequences for lane power states, PLL selection, DCC calibration, AON tuning, PCS/PMA override handshakes, FSM timing, and IRQ handling remain cross-file references.
- Legal enumerations and reset/default values for fields such as `PSTATE`, `RATE`, `WIDTH`, MPLL selection, EQ/cursor settings, RTUNE values, VBOOST/IBOOST levels, IRQ modes, ATB selections, DCC settings, and calibration modes are not defined here and must be resolved from hardware documentation or higher-level driver tables.
