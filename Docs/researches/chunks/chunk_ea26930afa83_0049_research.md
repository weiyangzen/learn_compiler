# Chunk Research: chunk_ea26930afa83_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 117691-120163

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header segment. It defines preprocessor constants for DPCSSYS CR2 raw lane and raw always-on lane bitfields. The range contains 2,473 source lines, about 2,113 `#define` entries, and 360 register comment anchors.

The chunk begins in the tail of the preceding `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` definition: line 117691 is only the reserved mask for that register, while the register comment and other fields are in the previous chunk. The chunk ends at `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR__ADDR_MASK`; subsequent fields for `RAWAONLANE3` continue in the next chunk.

## APIs And Exports

The public surface is entirely C preprocessor macros used by AMDGPU/DC register access code. Each register field is exported as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The constants are literal bit offsets and masks, mostly 16-bit masks with `L` suffixes such as `0x0001L`, `0x00FFL`, `0xFFFFL`, and reserved masks such as `0xFFFEL`. No functions, structs, enums, inline helpers, or executable APIs are introduced.

Primary register groups covered:

- `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_*`: IRQ status/clear fields for DCC on-demand, TX reset, TX request, and the tail of RX-to-TX serial loopback clear.
- `DPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and status interfaces, including MPLL state, TX/RX request/reset override, async controls, loopback enables, PMA data enables, RTUNE request/ack, MPHY PWM/termination controls, and RX adaptation phase-adjust override.
- `DPCSSYS_CR2_RAWLANE3_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM timing, clock delay, DCC/offcan/adaptation status, LOS masking, data-enable override, and OCLA/UPCS observation fields.
- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_*`: PCS/ATE override fields for RX/TX power, de-emphasis, data/clock valid, lane reset, bitlock/comma signals, polarity inversion, beaconing, refclk routing, MPLL loop master, and related test/control paths.
- `DPCSSYS_CR2_RAWAONLANE{0,1,2,3}_DIG_*`: repeated always-on lane definitions for analog front-end/adaptation/DFE/calibration/control state. Lane 3 is included through TX DCC bank address only in this chunk.

The repeated RAWAON lane blocks define the same shape for lanes 0, 1, 2, and part of 3: AFE offsets, RX adaptation IQ/FOM/ATT/VGA/CTLE/DFE taps, DFE references and data/bypass/error offsets, RX phase adjustment, MPLL coarse tune/status/disable, init power-up completion, fast flags, common calibration status, TX/RX disable overrides, RX LOS/signal-detect controls, RX PMA signal/squelch/vref/termination overrides, RX signal-detect calibration codes, generic calibration codes, RX DCC calibration code banks, TX DCC bank address/data/control, MPLL background control, firmware config words, lane transceiver mode fields, RX signal-detect config, TX DCC config, and TX/RX DCC/bypass controls.

## Control Flow

There is no runtime control flow in this chunk. The apparent structure is generated data layout:

1. A register comment anchor names the hardware register.
2. One or more `__SHIFT` macros assign bit positions.
3. Matching `_MASK` macros assign bit masks.
4. Reserved fields document unused or hardware-reserved bit ranges.

Driver control flow occurs elsewhere when these macros are consumed by register read/modify/write helpers. This chunk only supplies the bitfield contract those helpers rely on.

## State Semantics

The macros describe hardware state rather than software-owned memory. Important state classes visible here:

- IRQ state and clear bits for lane 3 TX/DCC events. Status fields and `*_CLR` fields are separate, so call sites must use the correct register for observation versus acknowledgement.
- PMA transfer override state with paired value/enable bits, for example `*_OVRD_VAL` plus `*_OVRD_EN`. These pairs gate whether software-provided values replace PMA/PCS signals.
- TX/RX reset, request, async, data-enable, beacon, loopback, and DWORD clock sync controls for raw lane 3.
- RX adaptation and calibration state: ATT/VGA/CTLE/DFE tap codes, phase adjustment maps, adaptation done flags, fast/skip calibration flags, and DCC calibration banks.
- Analog/front-end state: AFE/CTLE offsets, slicer controls, RX termination, vref generation, signal-detect HF/LF outputs, signal-detect filtering, and LOS masking.
- Firmware/configuration words represented as full-width fields (`DATA`, `FW_CONFIG`, `FW_CALIB`) with limited semantic detail in this generated header.
- Reserved bit ranges. Many registers occupy only low bits while the upper bits are reserved; preserving these bits during writes is likely required unless the hardware programming guide says otherwise.

## Dependencies

This file depends on external register address/offset headers to pair these shift/mask definitions with actual MMIO register indices. Cross-search shows matching offset macros in DPCS offset headers, for example `ixDPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_TX_OVRD_OUT`, `ixDPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR`, and related RAWAON registers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/*_offset.h`. The DCN-specific consumer code is not visible in this chunk.

The chunk is also structurally dependent on adjacent generated chunks:

- Previous chunk owns the complete definition for the register whose final reserved mask appears at line 117691.
- Next chunk owns the continuation after `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR`, including likely TX DCC data/control and the rest of the RAWAONLANE3 block.

## Risks

- Boundary truncation risk: line 117691 is a single field from a register whose context is outside this chunk, and line 120163 ends before the RAWAONLANE3 block is complete.
- Generated-header drift risk: these macros must match hardware register specs and corresponding offset headers exactly. Manual edits would be high risk because field shifts and masks are consumed by low-level register programming.
- Width-format inconsistency: nearby ASIC headers sometimes use zero-extended masks such as `0x0000FFFFL`, while this DCN chunk mostly uses shorter 16-bit forms such as `0xFFFFL`. They are numerically equivalent for these fields but text-based tooling must not assume fixed hex width.
- Reserved-bit write risk: many registers define large reserved masks. Consumers that build full register values without preserving reserved bits could disturb undocumented hardware behavior.
- Override-pair risk: value bits are often adjacent to enable bits. Setting a value without the corresponding enable, or enabling an unintended stale value, can change PHY behavior, training, loopback, or calibration state.
- Repetition risk: RAWAON lane blocks are near-identical across lanes 0-3. Copy/paste or generated mismatches in one lane could be hard to spot by inspection and should be validated mechanically against the generator or hardware database.

## Unresolved Cross-Chunk References

- Full `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` definition starts before line 117691 and must be merged from the previous chunk.
- `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR` starts at lines 120161-120163, but the surrounding RAWAONLANE3 TX DCC and firmware/control registers continue after this chunk.
- Consumers that combine these masks with `ix...` register offsets are outside this chunk; this report can identify macro names but not the runtime call paths that program them.
- The semantic meaning of many calibration/data fields (`DATA`, DCC code banks, fast flags, firmware config words) is not derivable from the generated mask names alone and requires hardware documentation or nearby driver usage.
