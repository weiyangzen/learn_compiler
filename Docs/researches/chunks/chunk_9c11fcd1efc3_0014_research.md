# Chunk Research: chunk_9c11fcd1efc3_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 31575-33995

## Scope

This chunk is a generated AMD DPCS 4.2.3 register field shift/mask header slice. It contains C preprocessor constants and register-name comments only. There are no functions, structs, executable statements, branches, loops, locks, allocations, or direct MMIO operations in this range.

The exported API shape is the generated macro namespace used by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range contains 2,146 `#define` lines grouped under 275 register comments. It starts inside the RAWLANE0 `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` register, so only that register's trailing mask macros are visible. It then covers the rest of RAWLANE0 lane-local PCS/FSM/IRQ/PMA/TX/RX/ATE definitions, all of the analogous RAWLANE1 definitions, and the beginning of RAWLANE2 definitions through `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_TXRX_TERM_CTRL_IN`.

## APIs And Macro Families

- RAWLANE0 PCS transfer and RX/TX lane controls: trailing `TX_PCS_IN` masks; `TX_OVRD_OUT`; `TX_PCS_OUT`; RX override input banks `RX_OVRD_IN`, `_1`, `_2`, `_3`; RX PCS input banks `RX_PCS_IN`, `_1`, `_2`, `_3`, `_4`; RX override/status outputs; RX adaptation ack/FOM; RX-directed TX pre/main/post controls; lane number and reserved registers; ATE override inputs; RX EQ delta IQ and RX EQ override inputs; TX/RX termination controls; and RX phase-2 calibration fields.
- RAWLANE0 FSM and monitor controls: `FSM_OVRD_CTL`, memory address/status monitor fields, fast RX startup/adaptation/calibration state encodings, fast supervisor/TX/RX detector/power/VCO state encodings, common calibration MPLL/RCAL status, continuous calibration/adaptation states, consolidated fast flags, CR lock status, TX DCC flags/status, OCLA fields, TX EQ update flag, and RX IQ phase offset.
- RAWLANE0 interrupt controls: reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable IRQ status and clear fields, consolidated IRQ masks, lane transceiver mode IRQ, RX phase-2 calibration request/disable IRQs, RX-to-TX serial loopback IRQ, DCC on-demand IRQ, and TX reset/request IRQs plus their clear fields.
- RAWLANE0 PMA transfer controls: lane/supervisor override input/output, supervisor PMA input banks, TX and RX PMA override/status banks, lane RTUNE control, MPHY override input/output, and RX adaptation override output.
- RAWLANE0 local TX/RX control and ATE controls: TX FSM/clock/DCC status/OCLA/uPCS OCLA fields; RX FSM/loss-of-signal mask/data-enable override/off-can continuous/adaptation continuous/uPCS OCLA fields; ATE RX/TX override banks; master MPLL loop selection; ATE RX voltage/current/equalization override banks; secondary RX override output; and secondary TX override input.
- RAWLANE1 repeats the full lane-local pattern visible for RAWLANE0, beginning at `DPCSSYS_CR1_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN` and continuing through secondary TX override input. The register names and bitfield layouts are lane-numbered copies for RAWLANE1.
- RAWLANE2 begins the same lane-local PCS sequence: TX override input banks, TX PCS input, TX override/status outputs, RX override input banks, RX PCS input banks, RX status/adaptation/FOM/TX-direction registers, lane number/reserved fields, ATE override input, RX EQ delta IQ override, and TX/RX termination controls. The chunk ends before the RAWLANE2 RX EQ override, FSM, IRQ, PMA, TX/RX control, and later ATE families.

## Control Flow And Programming Model

There is no executable control flow in this header slice. Runtime behavior is implied by the register-field names and is implemented by AMDGPU driver code that combines these constants with companion register offset/base-index headers.

The visible programming model is register bitfield packing and extraction:

- Callers write multi-bit values by shifting them by `__SHIFT` and masking with `_MASK`.
- Callers read hardware status by masking a register value and shifting it back to bit zero.
- Override registers generally pair a value bit or value field with an enable bit, for example reset/request/rate/width/pstate/data-enable/term-control/MPHY/ATE override fields.
- Status and handshake registers expose acknowledgements, IRQ status, clear bits, pending/active-style FSM flags, calibration state fields, adaptation results, and lane-local monitor values.

Several hardware sequences are implied but not implemented here:

- PCS TX/RX request, reset, data enable, power state, link rate, width, MPLL selection, and detect-RX handshakes use paired input, override, and output registers.
- RX adaptation and equalization sequencing uses AFE/DFE enable bits, adaptation request/continuous/off-can controls, adaptation acknowledgement, FOM, EQ gain/tap/CTLE fields, phase-2 calibration fields, and fast FSM state/status fields.
- Interrupt handling uses per-event status, per-event clear, and mask fields for RX/TX reset/request, rate/pstate/adaptation, loopback, phase-2 calibration, lane transceiver mode, and DCC events.
- PMA and MPHY handoff uses override input/output fields around supervisor, TX, RX, receiver-detect, termination, retention tune, and adaptation status paths.
- ATE/test paths can override RX/TX reset/request, adaptation enables, data enables, TX coefficients, TX impedance/boost/clocking, RX PLL/EQ/DCC state, voltage/current, termination, and master MPLL loop behavior.

## State Represented

The macros are compile-time constants and do not mutate software state. They describe hardware register state, including:

- Lane PCS state: TX and RX requests, acknowledgements, resets, rate/width/pstate, low-power detect, data enable, detect-RX request/result, MPLL selection/enables/states, and clock-sync override outputs.
- RX adaptation and equalization state: AFE/DFE enablement, adaptation request/continuous/off-can controls, LOS thresholds, VCO/ref load values, VCO low-frequency flags, adaptation FOM/ack, EQ attenuation/VGA/CTLE/DFE tap fields, EQ delta IQ, phase-2 calibration request/disable, and RX IQ phase offset.
- FSM state: fast startup/adapt/calibration substate fields, continuous calibration/adaptation substate fields, common MPLL/RCAL calibration status, CR lock, TX DCC flags/status, TX EQ update, and OCLA monitor fields.
- IRQ state: individual RX/TX event status bits, clear bits, IRQ masks, and sideband events such as lane transceiver mode, RX phase-2 calibration, loopback, and DCC on-demand.
- PMA/MPHY state: PMA lane/supervisor override handshakes, TX/RX PMA data/control/status fields, receiver-detect status, RTUNE, MPHY configuration and status, PMA clock/reset/request behavior, and RX adaptation override status.
- ATE/test state: manufacturing or validation override controls for resets, requests, adaptation/data enables, TX pre/main/post coefficients, impedance/boost, lane clock selection, RX PLL/EQ/DCC/VCO/ref load values, term controls, RX voltage/current fields, and master MPLL loop selection.

## Dependencies And Consumers

This chunk depends only on the C preprocessor and the generated AMD register-header naming convention. It must be paired with matching DPCS 4.2.3 offset/base-index definitions to identify actual MMIO addresses; this `*_sh_mask.h` slice provides field layouts but not register addresses.

Likely consumers are AMDGPU Display Core and PHY/DPCS support code using generated register access helpers, including code that builds register tables with names matching these macros. Those consumers provide:

- MMIO address selection and per-lane indexing.
- Read-modify-write discipline for preserving unrelated bits.
- Polling and timeout loops for ack/status/FSM/lock bits.
- Write-one-to-clear or latched-status behavior for IRQ clear fields.
- Legal enum values for multi-bit rate, width, pstate, FSM state, EQ, PLL, termination, and ATE fields.
- Required ordering for reset, request, calibration, adaptation, PMA/PCS handoff, and interrupt unmasking.

The visible lane-instance repetition means the same consumer logic is likely parameterized by RAWLANE number or uses generated per-lane register structs/tables elsewhere.

## Risks And Invariants

- The chunk is boundary-fragmented. RAWLANE0 `TX_PCS_IN` begins before line 31575, and RAWLANE2 continues after line 33995.
- Lane-local register families are highly repetitive. If RAWLANE0, RAWLANE1, and RAWLANE2 are expected to be layout-identical, any accidental shift/mask drift between lane instances would silently program different bits for the same logical field.
- Multi-bit masks expose widths but not valid values, units, reset values, signedness, or sequencing constraints. This applies to rate/width/pstate, VCO/ref load values, EQ gains/taps, LOS thresholds, FSM encodings, PLL calibration status, TX coefficients, termination controls, and ATE values.
- Reserved masks are present throughout. Driver code must avoid treating reserved bits as ordinary programmable state unless hardware documentation explicitly permits it.
- Status, ack, IRQ, clear, mask, and override-enable fields are adjacent to value bits. Incorrect read-modify-write or write-one-to-clear handling can lose events, clear pending IRQs, leave overrides active, or corrupt lane state.
- ATE and override fields can bypass normal PCS/PMA/FSM ownership. Using them outside controlled test or bring-up flows risks link training failures, bad calibration, stuck resets/requests, disabled data paths, or invalid TX/RX analog settings.
- Numeric macro correctness cannot be proven from this slice alone; it relies on the generator input and hardware register specification.

## Unresolved Cross-Chunk References

- Lines before 31575 contain the `__SHIFT` definitions and earlier masks for `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`, plus earlier RAWLANE0 PCS TX override input banks.
- Lines after 33995 contain the rest of RAWLANE2, including RX override output continuation, RX EQ override/phase-2 calibration, FSM, IRQ, PMA, TX/RX control, and later ATE/secondary override families.
- Companion DPCS 4.2.3 offset/base-index headers are required to map these field macros to actual register addresses.
- Driver source outside this header is required to resolve enum meanings, polling conditions, IRQ clear semantics, reset/request ordering, RX adaptation sequencing, PMA/PCS handoff rules, ATE safety constraints, and per-lane indexing.
- The generator source or hardware register database is not visible in this chunk, so reserved-bit policy, reset values, field access type, and lane-to-lane intentional differences remain unresolved.
