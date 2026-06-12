# Chunk Research: chunk_09de8ae5318b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 21936-24378

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 shift/mask header slice. It contains preprocessor constants only: no functions, types, storage, inline helpers, or executable logic. The macros encode bit positions and masks for DPCSSYS CR1 lane/common/raw-lane hardware register fields, intended to be paired with register offset definitions from the companion DPCS 3.1.4 offset header.

The chunk starts inside `DPCSSYS_CR1_LANE2_DIG_ANA_TX_OVRD_OUT` and ends inside `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT`, so both boundary register blocks are incomplete in this slice.

## API Surface

The exported API is 2,146 `#define` constants following the generated AMD register naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major visible macro groups:

- Tail of `DPCSSYS_CR1_LANE2_DIG_ANA_*` and `DPCSSYS_CR1_LANE2_ANA_*`: lane 2 analog TX/RX override, termination, EQ, calibration, status, MPHY, signal detect, DCC DAC, and reserved analog register field layouts.
- `DPCSSYS_CR1_LANE3_DIG_ASIC_*`: lane 3 ASIC-side lane/TX/RX override inputs and outputs, request/ack status, pstate/rate/width/MPLL selection, cursor/pre/post controls, reset, async, loopback, and repeated master-lane/digital-clock override fields.
- `DPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-state layouts for P0, P0S, P1, and P2, plus power-up timing, DCC CR bank, DAC control/range/select/ack/address, clock alignment, LBERT, and RX statistic/counter/match/control fields.
- `DPCSSYS_CR1_LANE3_DIG_ANA_*` and `DPCSSYS_CR1_LANE3_ANA_*`: lane 3 analog TX override, termination, EQ, status, DCC DAC override, fast-start/loopback/ACJTAG fields, and reserved analog TX registers.
- `DPCSSYS_CR1_RAWCMN_DIG_*`: common raw digital control for PHY reset, MPLLA/MPLLB override and bandwidth/SSC controls, lane FSM extension, common control, MPLL state, OCLA, supervisor analog override, firmware/PCS IDs, RTUNE values, SRAM built-in logic, power-gate override, supervisor override, VREF status, reset handshake, and miscellaneous common timing.
- `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS transfer interface TX/RX override and PCS input/output fields, adaptation acknowledgements/FOM, TX pre/main/post direction, lane numbering, ATE override, RX EQ override, termination control, and RX phase-2 calibration fields.
- `DPCSSYS_CR1_RAWLANE0_DIG_FSM_*`: raw lane 0 FSM override/status/monitor fields, fast RX startup/adaptation/calibration path controls, common calibration status, continuous calibration/adaptation flags, lock/status, TX DCC flags/status, OCLA, TX EQ update, RCAL status, and IQ phase offset.
- `DPCSSYS_CR1_RAWLANE0_DIG_IRQ_CTL_*`: raw lane 0 interrupt status, clear, and mask definitions for RX/TX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, loopback, and DCC on-demand events.
- Start of `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_*`: PMA transfer interface lane/supervisor/TX/RX override and PMA input acknowledgement fields.

Most masks are 16-bit hexadecimal values with an `L` suffix. This header supplies layout constants only; it does not describe legal enum values, access direction, sequencing, or MMIO addresses by itself.

## Control Flow

There is no runtime control flow in this chunk. The order is declarative and follows hardware register organization:

1. Complete part of lane 2 analog TX/RX and MPHY-related register field definitions.
2. Define lane 3 ASIC-facing override/status fields.
3. Define lane 3 TX power-control, timing, DCC, clock-alignment, LBERT, RX-stat, and analog TX field layouts.
4. Move into common raw digital CR1 definitions for PLLs, SSC, calibration, RTUNE, reset, power gating, and supervisor state.
5. Enter raw lane 0 PCS transfer-interface definitions for TX/RX request, reset, rate, width, adaptation, EQ, and loopback handshakes.
6. Define raw lane 0 FSM status/fast-path and IRQ status/clear/mask fields.
7. Begin raw lane 0 PMA transfer-interface fields, ending mid-register.

Any behavioral sequencing is implemented by downstream driver code that combines these masks and shifts with MMIO reads/writes.

## State And Data Model

The chunk models static hardware register bit layouts:

- `__SHIFT` constants encode the low bit of each register field.
- `_MASK` constants encode the field width and bit placement.
- Fields named `*_OVRD_VAL`, `*_OVRD_EN`, `*_OVRD_IN`, and `*_OVRD_OUT` expose override datapaths where one bit or field carries a forced value and a neighboring bit enables the override.
- Fields named `REQ`, `ACK`, `RESET`, `PSTATE`, `RATE`, `WIDTH`, `MPLL*`, `DATA_EN`, and `LPD` describe TX/RX power, link-state, and clock/PLL handshakes.
- Status-style fields such as `*_ACK`, `*_RESULT`, `*_VALID`, `*_STATUS`, `*_DONE`, `*_IRQ`, and `*_IRQ_CLR` are represented with the same macro form as control fields; the header does not encode read-only, write-one-to-clear, or side-effect semantics.
- Repeated lane and state patterns are represented by distinct macro names, not arrays. Lane 2 and lane 3 analog blocks share similar field layouts; raw lane 0 PCS/FSM/IRQ/PMA transfer blocks form a separate namespace.
- Many fields are split across registers by hardware naming, such as timing high/low parts, DCC bank address/data/select/ack, and fast RX calibration/adaptation sub-states.

There is no mutable C state in this file. State changes happen only when other code applies these constants to DPCS MMIO registers.

## Dependencies

Direct dependencies inside this chunk are only C preprocessor syntax and the generated register naming scheme. The file has no includes, function calls, type references, or macro invocations.

Repository-visible companion definitions:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` defines the matching `ix...` register offsets for registers in this chunk, for example `ixDPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_TX_PSTATE_P0`, `ixDPCSSYS_CR1_RAWCMN_DIG_MPLLA_OVRD_IN`, and `ixDPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`.
- Other DPCS/DCN generation headers contain similar or copied field names for nearby IP versions, so callers must keep the 3.1.4 offset and 3.1.4 shift/mask headers paired.
- Downstream AMDGPU display and PHY programming code is expected to consume these constants through generated register-access helpers or register table initializers; those helpers are outside this chunk.

## Risks

- Incorrect masks or shifts can silently corrupt DPCS MMIO programming, affecting PHY reset, PLL selection, TX/RX power sequencing, lane rate/width, equalization, termination, calibration, loopback, interrupt handling, and power-gate handshakes.
- Override fields are especially sensitive: setting an override enable bit with an unintended value can force a lane or common block away from hardware/firmware-controlled behavior.
- Status, clear, and mask registers have different access semantics, but the macro names alone do not enforce read-only or write-one-to-clear behavior. Misuse depends on downstream call sites.
- Repeated lane/common/raw-lane patterns are vulnerable to generator drift or manual copy mistakes because field names differ mainly by lane number, direction, or `_IN`/`_OUT` suffix.
- Boundary slicing makes this report incomplete for two registers: the lane 2 TX override register begins before this chunk, and the raw lane 0 PMA RX override register continues after it.
- Cross-generation headers define many identical-looking DPCSSYS symbols. Mixing `dpcs_3_1_4_offset.h` with another generation's sh/mask header, or vice versa, would be difficult to diagnose from compile-time behavior alone.

## Unresolved Cross-Chunk References

- Lines 21930-21935 contain the beginning of `DPCSSYS_CR1_LANE2_DIG_ANA_TX_OVRD_OUT`, including earlier shift definitions for `TX_ANA_CLK_SHIFT`, `TX_ANA_DATA_EN`, `TX_ANA_REFGEN_EN`, `TX_ANA_VCM_HOLD`, and `TX_ANA_CLK_EN`. Full coverage of that register depends on the previous chunk.
- Lines after 24378 complete `DPCSSYS_CR1_RAWLANE0_DIG_PMA_XF_RX_OVRD_OUT` with the remaining masks for RX reset, loopback, RX PMA data enable, and reserved bits, then continue into further raw lane 0 PMA transfer registers. Full coverage depends on the next chunk.
- Register offsets, base addresses, and instance mapping are outside this header slice and must be resolved from `dpcs_3_1_4_offset.h` or higher-level generated register tables.
- Enumerated values for fields such as `PSTATE`, `RATE`, `WIDTH`, MPLL dividers, SSC controls, EQ controls, calibration modes, and IRQ mask polarity are not defined here and require driver logic or hardware documentation.
