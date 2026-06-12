# Chunk Research: chunk_298a7dd7b22d_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Line range: 76623-79091

## Scope

This chunk is a generated AMD DCN 4.1.0 ASIC register bitfield header fragment. It exports C preprocessor constants for register field shifts and masks, not functions, types, or runtime code. The visible API surface is therefore the macro namespace consumed by AMDGPU/DC display register access helpers that compose, mask, shift, read, or write MMIO register fields.

The range starts in the middle of the `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN` register definition and ends at the close of `DPCSSYS_CR0_RAWAONLANE2_DIG_TX_DCC_CONT`. Adjacent chunks are required to see the complete surrounding source file, include guards, address constants, and the continuation after line 79091.

## Exported Macro APIs

The chunk exports `__SHIFT` and `_MASK` macro pairs for these hardware register families:

- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*` from lines 76623-76806 and 77401-77543. These cover lane 3 PCS transfer-interface RX/TX inputs, outputs, ATE overrides, PLL loop controls, lane numbering, RX adaptation status/FOM, EQ overrides, termination controls, PH2 calibration, valid/ack fields, and loopback/data enable controls.
- `DPCSSYS_CR0_RAWLANE3_DIG_FSM_*` from lines 76807-77016. These cover FSM override command fields, state/status monitors, fast calibration/adaptation flags, common calibration status, TX DCC flags/status, OCLA fields, TX EQ update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE3_DIG_IRQ_CTL_*` from lines 77017-77178. These define interrupt status, clear, and mask fields for RX reset/request/rate/pstate/adapt events, PH2 calibration events, lane mode and loopback events, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*` from lines 77179-77400. These expose PMA override and PMA input fields, supervisor controls, MPHY overrides, RX adaptation overrides, TX/RX FSM controls, clock controls, LOS/data-enable overrides, continuous adaptation status, and OCLA observability fields.
- `DPCSSYS_CR0_RAWAONLANE0_DIG_*`, `DPCSSYS_CR0_RAWAONLANE1_DIG_*`, and the beginning of `DPCSSYS_CR0_RAWAONLANE2_DIG_*` from lines 77544-79091. These repeat always-on lane debug/calibration/status surfaces for lanes 0, 1, and 2: AFE offsets, DFE offsets and reference levels, RX phase adjust, MPLLA/MPLLB tuning and disable, init/power status, RX adaptation controls/results, fast flags, common-calibration status, TX/RX disable overrides, LOS/signal-detect filters, PMA squelch/vref/termination overrides, signal-detect calibration codes, DCC calibration code banks, TX DCC bank address/data/control, firmware configuration fields, lane transceiver mode fields, RX signal-detect config, and TX/RX DCC bypass controls.

Each macro follows the file's generated convention:

- `REGISTER__FIELD__SHIFT` gives the right-shift amount for extracting or inserting `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask, generally using `L` suffixed constants.
- Reserved fields are explicitly named, so consumers can preserve or avoid touching undefined bits.

## Control Flow

There is no executable control flow in this chunk. Control effects are indirect: driver code elsewhere can use these macros with register helper macros to build read-modify-write operations, poll status bits, clear interrupts, or program hardware override paths.

The hardware-oriented flow implied by the register groups is:

1. PCS/PMA/FSM control fields define lane request, reset, rate, width, pstate, low-power detect, adaptation, PLL, DCC, and termination state.
2. Status and monitor fields expose ACK, adaptation completion/FOM, FSM state, calibration done/init bits, signal detect, squelch, DCC codes, and interrupt state.
3. Override fields provide test, firmware, or bring-up paths that can force values for reset/request, RX/TX disable, EQ, termination, PLL, lane mode, signal detect, loopback, and data enable.
4. Clear and mask fields around interrupt groups define the register-level contract for acknowledging or suppressing hardware events.

## State Model

The macros describe persistent hardware register state, not C storage. Important state categories visible in the chunk include:

- Lane 3 PCS RX/TX state: request/reset handshakes, RX ACK and adaptation ACK/FOM, RX/TX pre/main/post directions, lane number, PH2 calibration, valid indication, and ATE/override values.
- Lane 3 FSM state: manual override/jump controls, command start/break, memory address monitor, state/ready/ALU/wait/mask monitor bits, fast-path calibration flags, common calibration status, TX DCC status, OCLA observability, and RX IQ phase offset.
- Lane 3 interrupt state: per-event status bits, clear bits, and mask bits for RX, TX, lane mode, loopback, PH2 calibration, adaptation, and DCC events.
- Lane 3 PMA state: PMA override outputs and inputs for TX/RX data enable, reset/request, rate/width/pstate/LPD, PLL state/selection, analog boost, loopback, RX validity, supervisor controls, MPHY controls, and RX adaptation overrides.
- Always-on lane state for lanes 0, 1, and 2: analog adaptation codes, DFE tap/VDAC offsets, slicer control, phase adjustment, coarse PLL tune, fast flags, calibration status, TX/RX disable, LOS masking, signal-detect filtering/calibration, PMA squelch/vref/termination overrides, firmware configuration, lane mode, DCC memory bank access, and TX/RX DCC bypass controls.

Most fields are 16-bit register slices. Many registers are pure single-field `DATA`, `ADDR`, or `EN` layouts, while others pack multiple 1-bit enable/value pairs into one register.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- Address/name macros for the same registers are expected elsewhere in `dcn_4_1_0_sh_mask.h` or companion address headers; this chunk only provides field positions and masks.
- AMDGPU/DC register access macros or helpers are expected to combine these `_MASK` and `__SHIFT` symbols with MMIO reads/writes.
- The semantic correctness of these values depends on the DCN 4.1.0 register specification or generator input. There are no local assertions tying masks to shifts.
- The repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` layouts imply a generated per-lane hardware schema; driver code may rely on consistent naming and bit positions across lanes.

## Risks

- Because this is generated hardware ABI data, a wrong shift or mask can silently program the wrong hardware bit and affect display link training, lane calibration, interrupts, power state, or test/override behavior.
- Reserved-bit masks are exposed next to active fields. Callers must avoid writing reserved fields unless the register protocol explicitly requires preserving or setting them.
- Many override registers pair a value bit/field with a separate enable bit. Programming a value without the matching enable, or leaving an enable set after testing, can force lane behavior unexpectedly.
- Interrupt groups include status, clear, and mask registers with similar names. Confusing a clear bit with a status or mask bit could drop events or leave interrupts stuck.
- DCC bank address/data/control fields expose indirect calibration storage access. Incorrect sequencing outside this header could corrupt calibration data.
- The chunk boundary starts after the initial `REQ`, `RATE`, `WIDTH`, and `PSTATE` shift definitions for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN`; consumers need the previous chunk for the full register definition.

## Unresolved Cross-Chunk References

- Lines before 76623 contain the beginning of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN` and preceding RX override register definitions. The current chunk only shows that register from `LPD` onward.
- Lines after 79091 continue `DPCSSYS_CR0_RAWAONLANE2_DIG_*`, starting with additional lane 2 registers such as MPLL background/control and signal-detect/firmware/lane-mode surfaces visible immediately after the requested range.
- The merged per-file report should reconcile this chunk with earlier/later lane blocks to determine whether lane 0/1/2/3 register sets are complete and structurally identical.
- The actual include guard, generation provenance, base register offsets, and any `#include` dependencies are outside this chunk.
