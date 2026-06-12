# Chunk Research: chunk_7222fd921158_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 73887-76276

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR3_RAWLANE*` digital lane register fields. It contains preprocessor macro definitions and register-heading comments only. There are no functions, structs, enums, executable statements, or local storage declarations.

The macro API uses the standard generated field pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

All visible fields are 16-bit register layouts represented as `0x...L` masks and small integer shift constants. Most registers include `RESERVED_*` fields to cover unused high bits.

The chunk starts at the beginning of `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_SUP`, after earlier rawlane1 PCS/FSM definitions, and ends in the middle of `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK`. It therefore contains complete and partial logical sections rather than a full file-level unit.

## APIs And Data Defined

This slice defines compile-time register field constants for three raw lane instances:

- `RAWLANE1`: tail of the FSM/IRQ/PMA/TX/RX-control/ATE PCS section.
- `RAWLANE2`: a broad section from PCS TX/RX transfer fields through FSM, IRQ, PMA, TX/RX control, and ATE PCS fields.
- `RAWLANE3`: start of the same PCS/FSM/IRQ pattern, ending partway through the IRQ mask register.

Major API groups visible in the chunk are:

- FSM fast-path and calibration controls: single-bit fast/skip fields for supervisor support, TX common mode, TX RXDET, RX power-up, VCO wait/calibration, RX startup/adaptation/AFE/DFE/bypass/ref-level/IQ calibration, continuous calibration/adaptation/data/phase/AFE paths, TX/RX DCC fast flags, VPHUD/VREF/SIGDET flags, TX skip-supervisor calibration, CR register/memory lock bits, TX DCC flag/status bits, OCLA enables, TX EQ update flags, common MPLL/RCAL init/done status, RX IQ phase offset, and FSM override/status/memory monitor fields for rawlanes 2 and 3.
- IRQ control fields: reset-return request bits, RX reset/request/rate/pstate/adapt-request/adapt-disable status bits, matching clear bits, lane transceiver mode IRQs, RX phase-2 calibration request/disable IRQs, RX-to-TX serial loopback IRQs, DCC on-demand IRQs, TX reset/request IRQs, matching clear registers, and IRQ mask registers. `IRQ_MASK` exposes bit positions for RX request, RX rate, RX pstate, RX adaptation request/disable, RX reset, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback enable, and DCC on-demand masking; `IRQ_MASK_2` carries TX reset/request mask bits.
- PMA transfer and override fields: lane MPLLA/MPLLB enable in/out bits, lane override enable, supervisor MPLLA/MPLLB state override and PMA input state, TX/RX request/reset/beacon/async/data-enable override value and enable pairs, TX/RX PMA acknowledgement bits, lane RTUNE request/ack, MPHY override inputs/outputs for RX PMA PWM clocks/data/term control/async enable, and RX adaptation IQ phase adjust map override.
- TX/RX control fields: TX FSM wait time and RXDET allowance across P2/P1/P0s/P0, TX clock enable/select and async beacon wait time, TX DCC continuous status, TX/RX OCLA/UPCS OCLA enables, RX FSM enable and rate-change-in-P1, RX LOS mask counter, RX data-enable override and internal reference tracking counters, and RX off-cancel/adaptation continuous status.
- PCS/ATE transfer and override fields: TX/RX PCS override/input/output fields for pstate, low-power detect, width, rate, MPLL selection/enable, master MPLL state, async control, detect-RX request, boost, beacon, TX-to-RX/RX-to-TX loopback, data enable, RX loss-of-signal/LFPS/threshold controls, adaptation request/continuous/off-cancel, VCO/ref load overrides, RX valid override, RX equalization delta/IQ overrides, TX/RX termination control override/input, adaptation acknowledge/FOM, TX pre/main/post direction feedback, lane number, and reserved placeholders.

The rawlane2 and rawlane3 sections mirror many rawlane1 names with only the lane index changed. Consumers rely on exact macro spelling to combine these field constants with the matching register offsets from the companion generated offset header.

## Control Flow

There is no C control flow in this chunk. Runtime flow is only implied by the hardware field names:

- Override registers use `*_OVRD_VAL` plus `*_OVRD_EN` pairs, implying that driver code must first choose the intended forced value and separately enable the override.
- IRQ handling is split across status, clear, mask, and secondary mask registers. The header names bits but does not define the sequence for enabling, polling, acknowledging, or clearing events.
- Request/acknowledge pairs such as TX/RX PMA request/reset, lane RTUNE request/ack, calibration init/done, and RX adaptation request/ack imply hardware handshakes that must be sequenced elsewhere.
- FSM fields expose direct control and observation points: override enable, jump, step, branch, break, memory address monitor, status state, command-ready, ALU flags, wait-counter state, and mask-disable flags. These are debug/control hooks, not self-contained algorithms.
- Calibration fast/skip flags influence PHY training and state-machine paths. The legal combinations and timing requirements are not encoded by the macros.

## State And Data Effects

The macros themselves have no side effects. When used in register read/modify/write helpers, they address low-level DPCS CR3 raw-lane hardware state:

- Link training and PHY bring-up state: RX startup, AFE/DFE/ref-level/IQ/VCO/continuous calibration, adaptation phases, TX common mode, TX RX detection, TX DCC, and supervisor calibration.
- Power and rate state: pstate, low-power detect, RX/TX data enable, TX/RX width, rate selection, MPLLA/MPLLB enable/state, TX clock enable/select, wait timing, and async beacon timing.
- PMA and PCS boundary state: request/reset paths, acknowledgement bits, lane override input/output selection, TX/RX PMA data enable, PWM/async PMA control, termination control, boost, signal detect/loss-of-signal thresholds, and RX valid.
- Interrupt state: RX/TX request/reset, rate and pstate changes, adaptation request/disable, lane transceiver mode, phase-2 calibration request/disable, loopback, and DCC on-demand events.
- Debug and observation state: OCLA enables, FSM register/memory locks, FSM state/status monitors, memory address monitor, TX EQ update flag, TX DCC status, continuous status flags, adaptation FOM, lane number, and direction feedback fields.

All actual validation, read/write ordering, reserved-bit preservation, serialization, and error handling must be provided by the code that consumes these constants.

## Dependencies

- File-level include guards and generator metadata are outside this line range.
- Register address macros are not defined here. Consumers must pair these field constants with the corresponding DPCS 4.2.2 offset/header definitions, expected nearby under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- Higher-level AMDGPU/DCN/DPCS code supplies register access helpers, read-modify-write behavior, IRQ sequencing, lane selection, and hardware initialization policy.
- Numeric correctness depends on the hardware register database that generated this header. The chunk itself provides only field names, shifts, and masks, with no semantic documentation beyond names.
- The repeated rawlane pattern depends on lane-specific offsets matching the same rawlane number in these macro names. Accidentally combining a rawlane2 field macro with a rawlane1/rawlane3 offset would compile but address the wrong lane bits.

## Risks And Invariants

- The chunk is not a self-contained logical register family. It starts after earlier rawlane1 FSM fields and ends before the rest of rawlane3 IRQ masks and later rawlane3 sections.
- Most fields are dense 16-bit bitfields. A wrong shift/mask pair or stale generated value can silently corrupt unrelated hardware control bits.
- Reserved masks are layout documentation, not feature controls. Register writes should preserve reserved bits unless the hardware specification explicitly requires otherwise.
- Override enable bits are as important as override values. Enabling an override with an old value can force resets, requests, data-enable, clock, loopback, or calibration behavior unexpectedly; writing values without enables may have no intended effect.
- IRQ status, mask, and clear names are very similar. Confusing them can either drop interrupts, leave sticky status uncleared, or mask required lane events.
- FSM override, CR lock, calibration fast/skip, TX/RX reset/request, MPLL state, and PMA override fields are low-level PHY controls. Misuse can break link bring-up, training, hotplug recovery, or power-state transitions.
- Repeated lane sections make copy/paste errors easy: rawlane1, rawlane2, and rawlane3 macros often differ only by one digit.
- Several fields are multi-bit encoded values rather than booleans, including rate, width, pstate, wait counters, LOS thresholds, VCO/ref load values, boost/termination controls, IQ phase maps, and FSM state. The macros expose width but do not validate semantic ranges.

## Unresolved Cross-Chunk References

- The rawlane1 section before line 73887 contains earlier PCS/FSM definitions needed to understand the full rawlane1 register set. This chunk begins at `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_SUP`.
- The rawlane3 IRQ mask register continues after line 76276 with the remaining mask definitions, including at least the later bits of `DPCSSYS_CR3_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK`.
- Later rawlane3 IRQ mask 2, lane-mode IRQ, phase-2 calibration IRQ, loopback IRQ, DCC IRQ, TX IRQ, PMA, TX/RX control, and ATE PCS sections are outside this chunk.
- Rawlane0 and earlier rawlane1 definitions outside the chunk are needed to confirm whether all rawlane instances are intentionally symmetric.
- The companion offset header and any register table macros are needed to identify the exact addresses paired with these fields.
- Hardware documentation or generator source is needed to classify fields as read-only, write-one-to-clear, sticky, firmware-owned, or driver-writable; that access policy is not visible in this header slice.
