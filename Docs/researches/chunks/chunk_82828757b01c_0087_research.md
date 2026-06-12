# Chunk Research: chunk_82828757b01c_0087

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 209773-212267

## Scope

This chunk is a static register bitfield metadata slice from the generated AMD DCN 3.2.0 shift/mask header. It contains 2,072 preprocessor definitions across 423 visible register comment blocks. The exported surface is entirely `#define` constants, mostly paired `__SHIFT` and `__MASK` macros, for C20 PHY CR4 raw lane 3 and always-on raw lane register fields.

The chunk starts inside the `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_OVRD_IN_1` block and ends inside the `C20_PHY_CR4_RAWLANEAON1_DIG_TX_MPLLB_DCC_CTRL_RANGE_BANK_0` block, so both boundary register groups are partial in this chunk.

## APIs and Exported Macros

The only API surface is the macro namespace consumed by AMDGPU display code and register helper macros. Each field generally has:

- `<REGISTER>__<FIELD>__SHIFT`: bit position used to shift a field value.
- `<REGISTER>__<FIELD>_MASK`: mask literal used to isolate or compose the field.

Most masks are 16-bit values with an `L` suffix, matching the PHY register width visible in these raw-lane blocks. A few full-width value registers expose only a single field and therefore have compact `VAL_MASK` or whole-register masks.

Major register families visible in this chunk:

- `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_*`: firmware crossbar RX override/input/output, adaptation acknowledgment/FOM, TX pre/main/post direction hints, and RX clock control.
- `C20_PHY_CR4_RAWLANE3_DIG_RX_IRQ_CTL_*`: RX interrupt mask, enable flags, individual interrupt status bits, and individual clear bits for reset, request, rate, pstate, adaptation, term control, and margining events.
- `C20_PHY_CR4_RAWLANE3_DIG_RX_CTL_*`: RX control/status fields for term code, off-cancellation/adaptation status, adaptation mode/selection/FOM, reference errors, phase adjust, IQ/margin deltas, FSM control interrupt enables, IQ code read/write, and PMA crossbar fields.
- `C20_PHY_CR4_RAWLANE3_DIG_FSM_*`: lane 3 firmware/FSM override controls, jump bank, memory breakpoints, address/status monitors, scratch registers, CR lock, fast-path enable flags, skip-calibration controls, and RX calibration status.
- `C20_PHY_CR4_RAWLANEAON0_DIG_TX_*`: always-on lane 0 TX firmware states, SRAM recovery, CCA timing, startup/continuous algorithm controls, fast flags, TX high-priority protection, lane transceiver mode, initial power-up, TX disable override, MPLLA/MPLLB DCC bank data, calibration completion, selected-bank DCC codes, and TX input status.
- `C20_PHY_CR4_RAWLANEAON0_DIG_RX_*`: always-on lane 0 RX startup calibration skip controls, startup adaptation skip controls, continuous calibration/adaptation skip controls, fast flags, VDAC/IDAC offsets, DCC bank data, IQ calibration, calibration done flags, adaptation bank values, DFE tap offsets, TX equalization direction/threshold controls, generic adaptation control words, CDR detector/recovery, RX override/input/output, signal detect filtering, and PMA override output.
- `C20_PHY_CR4_RAWLANEAON1_DIG_TX_*`: beginning of always-on lane 1 TX definitions mirroring the lane 0 TX firmware-state, SRAM recovery, algorithm-control, fast-flag, protection/mode, power-up, override, and MPLLA/MPLLB DCC bank pattern.

## Control Flow

There is no executable control flow in this chunk. Build-time control flow is limited to normal C preprocessing: including this header makes the macros available to downstream C code. Runtime sequencing is imposed by the code that reads or writes the corresponding MMIO/register addresses, not by this file.

The macro organization nevertheless implies hardware workflows:

- RX firmware handshakes use override input/output macros, request/ack bits, adaptation request bits, and RX valid override bits.
- RX IRQ handling uses mask/enable/status/clear register groups: downstream code can enable interrupt sources, detect latched status bits, and clear individual causes.
- RX calibration/adaptation control uses skip bits, selected-bank fields, done bits, IQ/DCC code fields, and reference/error/FOM status fields.
- TX calibration control uses MPLLA/MPLLB DCC range/full/half bank fields, calibration done bits, selected-bank readback fields, and startup/continuous skip controls.
- FSM control uses override, jump, status, breakpoint, lock, scratch, fast, and skip fields to influence or inspect embedded PHY firmware behavior.

## State

The chunk defines symbolic access to hardware state rather than owning software state. State represented by the macros includes:

- RX lane state: reset/request/rate/pstate/adaptation/margining/term-control interrupt status and clear bits.
- RX tuning state: adaptation mode, FOM, IQ limits, IQ code read/write fields, phase adjustment, margin deltas/status/errors, DCC data/bypass/phase values, and calibration completion flags.
- RX analog controls: VDAC/IDAC offsets, attenuation/CTLE/VGA/DFE tap values, signal-detect filtering, termination, vref generator, and PMA overrides.
- TX tuning state: DCC control ranges, common-mode/differential DCC codes, per-bank calibration-done flags, selected calibration bank, high-priority protection, and lane transceiver mode.
- Firmware/FSM state: scratch registers, memory breakpoints, address/status monitors, fast-mode bits, skip-calibration bits, and CR lock fields.

Many fields are explicit override/value pairs such as `<signal>` plus `<signal>_OVRD_EN`, so callers must preserve the pairing semantics when composing writes. Reserved masks are present throughout and should be treated as documentation for bits that must not be modified casually.

## Dependencies and Consumers

This file depends only on the C preprocessor and its own include guard established earlier in the header. The macros are not self-contained register addresses; they are the shift/mask half of the generated ASIC register API and are normally paired with address macros from the matching DCN 3.2.0 register header.

Likely consumers are AMDGPU DCN display/PHY code paths under `drivers/gpu/drm/amd/` that use generated register helper patterns to compose field writes and reads. The exact consumers are outside this chunk. Any code using these definitions must know the correct base register, lane instance, register width, and read/write side effects from adjacent generated headers or hardware documentation.

## Risks

- Bitfield drift is high impact: a wrong shift or mask can write the wrong PHY control bit, potentially breaking link training, calibration, interrupts, or power sequencing.
- The chunk is repetitive and generated; hand edits are risky because lane 0/lane 1 and bank 0-3 definitions are patterned but not guaranteed interchangeable.
- The chunk begins and ends mid-register-family. Reviewing it in isolation can miss the first or last field of boundary registers.
- Many macros expose reserved bits. Downstream code must avoid using reserved masks as writable fields unless hardware documentation explicitly allows it.
- Override/value pairs are easy to misuse: setting an override value without its override enable bit, or leaving an override enable asserted, can force stale hardware behavior.
- IRQ status/clear naming is mechanical. Callers must verify whether clear bits are write-one-to-clear, pulse, or level semantics in the register documentation because this header only gives positions and masks.
- DCC, IQ, VDAC/IDAC, and DFE tuning fields are hardware-sensitive calibration controls. Incorrect writes can degrade signal quality rather than failing obviously at compile time.

## Unresolved Cross-Chunk References

- Lines before 209773 contain the beginning of `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_OVRD_IN_1`, including its register comment and earlier field definitions. This chunk starts at `WIDTH_OVRD_EN__SHIFT`, so the `PSTATE`, `LPD`, `RATE`, and other earlier fields must be resolved from the previous chunk.
- Lines after 212267 continue `C20_PHY_CR4_RAWLANEAON1_DIG_TX_MPLLB_DCC_CTRL_RANGE_BANK_0` and likely the remaining always-on lane 1 TX/RX bank and calibration definitions. The full lane 1 mirror cannot be confirmed from this chunk alone.
- Register address definitions, instance mappings, and any `*_BASE_IDX` metadata are outside this `*_sh_mask.h` chunk and must be correlated with the matching generated DCN 3.2.0 register-address header.
- Actual reader/writer call sites and helper macros that interpret these shifts/masks are outside the chunk, so runtime side effects and sequencing constraints are inferred from field names rather than confirmed here.
