# Chunk Research: chunk_1af340cb244a_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 26799-29278

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 register shift/mask header segment. It is data-only C preprocessor content: no functions, types, storage, include directives, branches, loops, or executable statements are present.

The requested span contains 2,108 visible `#define` constants, split into 1,055 `__SHIFT` macros and 1,053 `_MASK` macros, plus 372 visible register-comment blocks. The slight shift/mask mismatch is caused by chunk boundaries: the first line is the final mask from `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3`, and the last line ends inside the shift definitions for `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`.

Major visible families:

- Tail of CR1 raw lane 2 PCS transfer override fields.
- Full CR1 raw lane 3 PCS, FSM, IRQ, PMA transfer, TX/RX control, and ATE override field groups.
- Repeated CR1 raw always-on lane 0, lane 1, and most of lane 2 adaptation/calibration/status/override groups.

## APIs And Data Defined

The exported API is the generated macro namespace consumed by AMDGPU register helper code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

For CR1 raw lane 3, visible register groups include:

- PCS transfer input/output controls for TX/RX: `TX_OVRD_IN`, `TX_OVRD_IN_1`, `TX_PCS_IN`, `TX_OVRD_OUT`, `RX_OVRD_IN`, `RX_OVRD_IN_1`, `RX_PCS_IN*`, `RX_OVRD_OUT*`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_TXPRE_DIR`, `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, lane number, reserved scratch fields, ATE override inputs, RX equalization overrides, TX/RX termination controls, and RX phase-2 calibration.
- FSM controls and status: override control, memory address/status monitors, fast RX startup/adaptation/calibration step enables, continuous calibration/adaptation flags, `FAST_FLAGS`, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common calibration MPLL/RCAL status, and RX IQ phase offset.
- IRQ fields: individual RX reset/request/rate/pstate/adaptation/phase-calibration/lane-loopback/DCC/TX request interrupt status and clear bits, plus `IRQ_MASK` and `IRQ_MASK_2`.
- PMA transfer controls: lane/supervisor/TX/RX PMA override and PMA-in fields, RTUNE control, MPHY override fields, and RX adaptation override output.
- TX/RX control fields: TX FSM/clock/DCC/OCLA status and RX FSM/LOS/data-enable/off-cancel/adapt-continuation/OCLA status.
- PCS ATE override groups for TX/RX, master MPLL loop, RX valid override output, and TX data/async loopback override input.

For CR1 raw always-on lane 0-2, visible repeated groups include:

- Analog/adaptation observation fields such as AFE attenuation/CTLE offsets, RX adaptation IQ/FOM, DFE summer/phase/ref-level/data/bypass/error offsets, RX IQ phase adjust, MPLLA/MPLLB coarse tune, power-up done, RX ADPT ATT/VGA/CTLE/DFE tap status, RX adapt done, slicer control, common-calibration MPLL/RCAL status, and fast flags.
- Adaptation control placeholders `ADPT_CTL_0` through `ADPT_CTL_7`, MPLL disable, TX/RX override input, RX LOS mask control, RX signal-detect filter control, RX signal statistics, PMA squelch/VREF/termination/signal-detect overrides, signal-detect calibration and code fields, calibration code placeholders, RX DCC calibration codes, TX DCC bank address/data/control, MPLL background control, firmware adaptation/calibration config, lane transceiver mode override/input, and RX signal-detect config.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is indirect: driver code includes this header, combines these constants with matching register-offset macros, then uses register helper macros or raw read/write helpers to program hardware fields.

The implied consuming flow is:

1. Select a DPCS 3.1.4 CR1 register index from the companion offset header.
2. Use a matching `__SHIFT`/`_MASK` pair from this header to encode a field value or extract a field from a register value.
3. Perform an MMIO or indexed-register read/modify/write through AMDGPU display/DPCS access helpers.
4. Hardware applies or reports lane PCS/PMA/FSM/IRQ/adaptation/calibration state.

Because these are token-pasted C macros, the register and field names are compile-time API. A spelling or prefix mismatch can break compilation, while a numeric mask/shift mismatch can compile cleanly and change hardware behavior.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with hardware bit-layout constants.

When consumed by driver code, the fields represent or control hardware state such as:

- TX/RX reset, request, pstate, low-power detect, width, rate, MPLL selection/enable/state, async enable, beacon enable, loopback, data enable, and valid/ack handshakes.
- RX adaptation request/continuous/off-cancel controls, loss-of-signal thresholds, VCO/reference lock override values, phase-2 calibration requests, equalization deltas, TX pre/main/post cursor direction values, and adaptation figure of merit.
- FSM fast-path and continuous calibration flags for RX startup, AFE/DFE/bypass/ref-level/IQ calibration, RX/TX power and VCO steps, supervisor steps, common calibration status, CR lock, TX DCC status, and OCLA observation.
- Interrupt status, mask, and clear bits for RX/TX reset/request, rate, pstate, adaptation, phase calibration, lane loopback, DCC on-demand, and TX request events.
- PMA lane/supervisor/TX/RX override values, RTUNE, MPHY controls, RX adaptation override output, TX/RX FSM status, TX clock status, RX LOS/data-enable/off-cancel/adaptation continuation status.
- Always-on lane analog calibration/adaptation state: AFE/DFE offsets, adaptation codes, DFE tap status, slicer control, signal-detect filter/calibration/code fields, PMA squelch/VREF/termination overrides, DCC calibration code banks, MPLL disable/background controls, firmware adaptation/calibration payloads, and lane transceiver mode.

Most fields are 16-bit register subfields with masks ending in `L`, including many high-bit masks such as `0x8000L`. Some fields are full-width 16-bit payloads (`0xFFFFL`) for bank address/data or firmware calibration values.

## Dependencies

- The matching address/index API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`. This chunk's field macros correspond to `ixDPCSSYS_CR1_RAWLANE*` and `ixDPCSSYS_CR1_RAWAONLANE*` register index macros there.
- Runtime consumers depend on AMDGPU/DC register access helpers that expect the generated `__SHIFT` and `_MASK` naming convention and combine these field constants with offset/index constants.
- The semantic source of truth for reset values, legal values, access type, write-one-to-clear behavior, polling requirements, and power/clock sequencing is not present in this header. Those details must come from the hardware register database/specification or from the AMDGPU display code paths that use these constants.
- Neighboring chunks are needed for the include guard, license/provenance, complete lane 2 context before line 26799, and the rest of raw always-on lane 2 and later lane/register families after line 29278.

## Risks And Invariants

- Generated-register fidelity is the main invariant. Numeric errors in a mask or shift can silently misprogram hardware while still compiling.
- Shift/mask pairs must stay matched by exact register and field prefix. Similar lane 0/1/2/3 names make copy/paste mistakes hard to detect by inspection.
- Repetition across `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` is intentional; each prefix selects a distinct lane instance. Apparent duplicate field layouts should not be deduplicated manually in this header.
- Status, mask, override-enable, override-value, and clear fields are semantically different even when they use adjacent or identical bit positions in related registers.
- Reserved fields are still defined with masks and should generally be preserved during read/modify/write unless a hardware sequence explicitly requires writing them.
- Boundary incompleteness matters: this chunk starts after the shifts for `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3` and ends before the masks for `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`.
- The `L` integer suffix and high-bit 16-bit masks rely on consumers treating these as hardware bit masks, not signed arithmetic values.
- This header does not encode whether a field is read-only, write-only, sticky, latched, write-one-to-clear, protected by a lock bit, or valid only under certain clock/power states.

## Unresolved Cross-Chunk References

- Previous chunk needed for the beginning of `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_ATE_RX_OVRD_IN_3` and the broader CR1 raw lane 2 PCS/FSM/PMA context.
- Previous file chunks are needed for the include guard and generated-header metadata.
- Subsequent chunk needed for the remaining `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG` masks and the following raw always-on lane 2 or lane 3 groups.
- `dpcs_3_1_4_offset.h` is required to map the field macros in this chunk to concrete `ixDPCSSYS_CR1_*` register indices.
- Driver implementation files outside this header are required to determine which fields are actively used, which values are legal for each field, and which status/IRQ bits require explicit clear or polling sequences.
