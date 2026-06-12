# Chunk Research: chunk_7c3d01443b36_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 35770-38172

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header segment. It does not define C functions, structs, enums, storage, or executable control flow. Its API surface is preprocessor constants used by register access code elsewhere in the AMDGPU DRM driver to compose, extract, and preserve bitfields in 16-bit DPCS/CR1 lane registers.

The chunk starts inside the `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR` macro block: the field comment and first field shift are immediately before line 35770. It ends inside `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3`: only the first two mask macros for that register are in range, while the remaining masks and next register begin after line 38172.

## Exported Macro API

The chunk contains 2,098 `#define` constants: 1,051 field `__SHIFT` constants and 1,047 field `_MASK` constants. Each register block is introduced by a `//<REGISTER>` comment and then emits one macro per field shift plus one macro per field mask. Consumers are expected to use the register-name/field-name convention:

- `DPCSSYS_CR1_<lane/register>__<field>__SHIFT` gives the bit offset.
- `DPCSSYS_CR1_<lane/register>__<field>_MASK` gives the pre-shifted bit mask.
- `RESERVED_*` fields mark bits that should normally be preserved or ignored by software.

Major register families visible in this chunk:

- `RAWLANE2`: IRQ status/clear bits, PMA transfer overrides, TX/RX control, PCS ATE overrides, and PCS TX override tail from lines 35770-36190.
- `RAWLANE3`: PCS TX/RX overrides and status, FSM calibration/status/fast flags, IRQ status/clear/mask bits, PMA transfer overrides, TX/RX control, and PCS ATE override blocks from lines 36191-37275.
- `RAWAONLANE0`: always-on lane analog/adaptation state and controls from lines 37276-37801.
- `RAWAONLANE1`: the same always-on lane analog/adaptation pattern begins at line 37802 and continues through the chunk end at line 38172.

## Functional Areas

### Interrupt Control

The chunk covers single-bit interrupt state and clear registers for lane events such as RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, DCC on-demand, TX reset, and TX request. For `RAWLANE3`, it also includes reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable, paired clear registers, and aggregate IRQ mask registers.

The macro shape is regular: event registers expose the event bit at bit 0 with `RESERVED_15_1`, while mask registers pack multiple event mask bits into low positions and reserve the upper range. Register-access code must choose the correct status, clear, or mask register; the header only provides bit positions.

### PMA Transfer and Override Controls

For `RAWLANE2` and `RAWLANE3`, `DIG_PMA_XF_*` macros describe the PCS/PMA interface:

- MPLL lane/supervisor state override inputs and PMA-observed state inputs.
- TX override output fields for request, reset, beacon, async drive/enable, DWORD clock sync, serial loopback, and PMA data enable.
- RX override output fields for request, reset, parallel loopback, and PMA data enable.
- PMA acknowledgement inputs for TX and RX, lane RTUNE request/acknowledge, MPHY PWM/term control override fields, and RX adaptation override output.

These constants are state-control API for low-level link bring-up, testing, and power/clock coordination. The fields are mostly 1-bit value/enable pairs, so callers must set both override value and override enable fields consistently.

### TX/RX Lane Control

`DIG_TX_CTL_*` and `DIG_RX_CTL_*` blocks define finite-state-machine overrides and status mirrors for TX/RX control. Visible fields include TX/RX request/reset override value and enable bits, forced request/reset bits, rate-change and PMA data-enable controls, clock control fields, DCC continuous status, off-channel/adaptation continuous status, LOS mask count, and OCLA/UPCS OCLA monitor values.

The `*_FSM_CTL` blocks are stateful control points: incorrect use can force reset/request states or bypass normal lane sequencing. The `*_STATUS` and `*_OCLA` fields are readback/monitor surfaces rather than procedural code.

### PCS Interface and ATE Overrides

The `DIG_PCS_XF_*` blocks expose PCS-facing fields for both normal lane operation and automated test equipment paths:

- TX override input fields include pstate, low-power detect, width, rate, MPLL selection/enables, master MPLL state override, async enable, beacon, preset, coefficients, de-emphasis, predriver, and TX data/async data override fields.
- RX override/input fields include pstate, termination, width, rate, MPLL selection/enables, master MPLL state override, polarity inversion, VGA/CTLE/DFE controls, adaptation controls, phase calibration, adaptation acknowledgements/FOM, and directed TX pre/main/post values.
- ATE override input blocks define high-density override controls for RX and TX analog/test fields, including termination, power, PLL, signal-detect, clock, data, reset, loopback, and PMA data enable controls.

The chunk transitions from `RAWLANE2` PCS TX override tail to `RAWLANE3` PCS blocks at line 36191. The `RAWLANE3` section is more complete in this chunk than the `RAWLANE2` view; earlier `RAWLANE2` PCS blocks are cross-chunk dependencies.

### FSM and Calibration Flags

`RAWLANE3_DIG_FSM_*` blocks define override and monitor bits for lane FSM behavior. Covered registers include FSM override control, memory address/status monitors, fast-path calibration controls for RX startup/adapt/AFE/DFE/bypass/reference/IQ/VCO and TX common-mode/RX-detect, common calibration MPLL/RCAL status, CR lock, TX DCC flags/status, TX equalization update flag, RX IQ phase offset, and combined fast flags.

These are not function calls, but they materially influence control flow in firmware/hardware state machines. Driver code using these masks can bypass or accelerate hardware calibration stages.

### Always-On Lane Analog/Adaptation Registers

The `RAWAONLANE0` and `RAWAONLANE1` sections define always-on lane masks for analog offsets, adaptation results, and calibration controls:

- AFE/CTLE IDAC offsets, RX IQ/adaptation FOM, DFE summer/phase/data/bypass/error offsets, DFE even/odd reference levels, phase adjust linear/map values, and RX IQ phase adjust.
- MPLLA/MPLLB coarse tune, MPLL disable, common calibration status, and initial power-up done bits.
- Adaptation readbacks for ATT/VGA/CTLE/DFE taps, adaptation done, generic `ADPT_CTL_0` through `ADPT_CTL_7`, and fast flag sets.
- TX/RX disable override, LOS mask count, signal-detect filter/statistics, RX signal-detect/squelch/termination override outputs, RX signal-detect calibration/code fields, RX VREF/DCC/calibration code fields, TX DCC bank/config fields, firmware config fields, and lane transceiver mode override/input fields.

`RAWAONLANE0` is complete through `TX_DCC_CONFIG` in this chunk. `RAWAONLANE1` mirrors the early and middle subset but is truncated during `RX_OVRD_OUT_3`.

## Control Flow and State

There is no CPU-side branch, loop, or call control flow in this chunk. The relevant control flow is indirect:

- Software includes this header and uses these constants in read/modify/write sequences against memory-mapped DPCS registers.
- Value/enable override pairs define whether hardware FSM state or software-forced values drive lane behavior.
- IRQ status/clear/mask fields feed interrupt handling flows in other source files.
- Calibration and fast flag masks alter hardware/firmware sequencing for link training, receiver adaptation, DCC, VREF, signal detect, and MPLL/RCAL state.

No mutable C state is declared here. Hardware register fields represented by the macros are the state. Reserved masks are part of the state contract because write paths must avoid unintentionally changing reserved bits.

## Dependencies

This header segment depends on the wider generated ASIC register header set for actual register offsets, include guards, and consumers:

- Register address definitions are expected in companion DPCS 4.2.0 offset/header files, not in this `_sh_mask.h` chunk.
- Callers in AMDGPU display/link code must pair these masks with register access helpers such as read/modify/write macros in the DRM AMD codebase.
- Macro naming and bit positions must remain synchronized with the hardware register database used to generate this file.
- Cross-lane repetition implies consumers may select lane-specific macro names directly rather than computing lane offsets from a generic field schema.

## Risks

- The chunk boundaries split two register blocks. A chunk merge must recover the missing `RAWLANE2...LANE_XCVR_MODE_IRQ_CLR` field shift from the previous chunk and the remaining `RAWAONLANE1...RX_OVRD_OUT_3` masks from the next chunk.
- Many override registers contain adjacent value/enable fields. Setting an override value without its enable, or enabling an override with a stale value, can produce misleading behavior during link training or hardware debug.
- Reserved fields are explicitly masked. Write code that constructs full register values without preserving reserved bits can corrupt undocumented hardware state.
- Similar names repeat across `RAWLANE2`, `RAWLANE3`, `RAWAONLANE0`, and `RAWAONLANE1`; copy/paste mistakes can target the wrong lane or the wrong side of the PCS/PMA boundary.
- Some field names carry generated spelling quirks such as `TRESH` and lowercase `data`. Consumers must use the exact macro spelling.
- The header has no type checking. Incorrectly combining a mask from one register with a shift from another register is a compile-time-valid logical bug.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR1_RAWLANE2_DIG_IRQ_CTL_LANE_XCVR_MODE_IRQ_CLR` is outside this range, including the register comment and `LANE_XCVR_MODE_IRQ_CLR__SHIFT`.
- Previous chunk: earlier `RAWLANE2` IRQ mask and PCS interface definitions likely precede this chunk; this chunk only captures a tail subset before transitioning to `RAWLANE3`.
- Next chunk: `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3` is incomplete at line 38172. Remaining masks for LF enable, HF value/enable, and reserved bits begin after the range, followed by additional `RAWAONLANE1` signal-detect/calibration definitions.
- Whole-file context: include guards, generation provenance, register offset pairing, and final `#endif` are outside this chunk.
