# Chunk Research: chunk_3beed08d9b67_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 33996-36448

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains C preprocessor field constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for DPCS lane, FSM, IRQ, PMA, PCS, TX/RX control, and always-on lane registers. There are no functions, structs, enums, variables, includes, executable statements, or register address offsets in this range.

The range starts at the complete `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_OVRD_OUT_1` field block, immediately after preceding raw-lane-2 PCS override/termination fields. It ends after the complete `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_ADPT_VGA` field block, before later always-on lane 1 adaptation fields. Within the requested lines there are 2,124 `#define` entries: 1,087 shift macros and 1,037 mask macros.

## APIs And Register Contracts

The exported API is the generated macro namespace consumed by AMDGPU register access code:

- `...__SHIFT` gives the least-significant bit position for a hardware register field.
- `..._MASK` gives the raw 16-bit field mask, usually with an `L` suffix.
- Prefixes encode the DPCS register bank and lane instance: `DPCSSYS_CR1_RAWLANE2_DIG_*`, `DPCSSYS_CR1_RAWLANE3_DIG_*`, `DPCSSYS_CR1_RAWAONLANE0_DIG_*`, and the beginning of `DPCSSYS_CR1_RAWAONLANE1_DIG_*`.

Major visible register groups:

- `RAWLANE2` tail: PCS RX override and RX equalization override fields, RX phase-2 calibration request/ack fields, FSM override/status/fast calibration flags, IRQ status/clear/mask fields, PMA lane/supervisor/TX/RX/MPHY override fields, TX/RX control status fields, and ATE/PCS test override fields.
- `RAWLANE3`: a near-complete parallel lane-3 block covering PCS TX/RX override and status inputs, RX adaptation feedback, lane number and reserved registers, ATE override controls, RX EQ and termination controls, phase-2 calibration, FSM controls and monitors, IRQ status/clear/masks, PMA interface override/status fields, TX/RX control, and final ATE/PCS override tails.
- `RAWAONLANE0`: always-on lane-0 analog/adaptation readback and control fields, including AFE/DFE offsets, RX IQ/ATT/VGA/CTLE/DFE adaptation values, fast calibration flags, MPLL disable/status, TX/RX override, LOS and signal-detect controls, RX override outputs, signal-detect calibration/readback codes, DCC calibration codes, TX DCC bank access, firmware configuration words, transceiver mode overrides, and TX DCC configuration.
- `RAWAONLANE1` beginning: always-on lane-1 AFE/DFE/RX adaptation readbacks through ATT and VGA adaptation values.

## Control Flow

There is no local control flow. File order is the only sequencing signal:

1. Finish lane-2 PCS/FSM/IRQ/PMA/TX/RX-control/ATE field declarations.
2. Define the corresponding lane-3 PCS, FSM, IRQ, PMA, TX/RX-control, and ATE field declarations.
3. Transition from raw per-lane PCS/PMA control into always-on lane 0 adaptation, calibration, signal-detect, DCC, firmware, and mode fields.
4. Begin the same always-on lane 1 adaptation/readback pattern and stop after its RX VGA adaptation field.

Runtime sequencing is external. Driver code includes this header, pairs these masks with companion address macros, packs or extracts fields through AMDGPU register helpers, then performs MMIO reads/writes or polling. Any required ordering, delays, write-one-to-clear behavior, or calibration handshake semantics are not represented by this header slice.

## State And Data Effects

This chunk allocates no storage and mutates no software state. It describes hardware state that downstream code may read, write, poll, or clear:

- PCS/PMA override state: TX/RX enable, electrical-idle, polarity, data, beacon, clock, rate, power state, PLL clock, reset, loopback, termination, and lane transceiver mode override values and enables.
- RX equalization and adaptation state: AFE gain, attenuator level, CTLE boost/pole, DFE tap values, IQ/phase adjustment, reference levels, slicer controls, adaptation figure-of-merit, and adaptation-done flags.
- Calibration state: RX startup/adapt/AFE/DFE/bypass/reference-level/IQ/VCO/continuous calibration flags, phase-2 calibration request/ack fields, common calibration MPLL/RCAL status, signal-detect calibration controls, VREFGEN and IOFF/ICONST calibration codes, RX DCC calibration codes, and TX DCC bank/data/continuous controls.
- FSM and monitor state: override jump address, command start, override enable, break control, memory-address monitor, FSM state, command-ready status, ALU flags, wait-count flags, read/write mask disabled flags, OCLA monitor data, and lock bits.
- Interrupt state: reset/request/rate/P-state/adaptation/phase-2/loopback/DCC/TX IRQ status bits, clear bits, and mask bits for raw lanes 2 and 3.
- Always-on lane firmware and mode state: firmware MM/adaptation/calibration configuration words, MPLL disable, signal-detect output overrides, filtered signal-detect counters, LOS mask control, statistics status, and lane transceiver mode input/override fields.

Names such as `*_OVRD_EN`, `*_ACK`, `*_REQ`, `*_CLR`, `*_MASK`, `*_DONE`, `*_INIT`, `*_CMD_START`, `*_LOCK`, and `*_DISABLE` indicate command, handshake, mask, or sticky status fields. Correct access mode and side effects must come from hardware metadata and usage sites outside this chunk.

## Dependencies

- This slice depends only on the C preprocessor and the surrounding generated header context.
- These macros must be paired with companion DPCS 4.2.3 register address/base-index definitions, likely from the matching generated `dpcs_4_2_3_d.h` style header. This chunk defines bit layouts but no MMIO addresses.
- Consumers are AMDGPU/DC/DPCS register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing/extraction helpers, or equivalent MMIO access paths.
- Semantic correctness depends on AMD ASIC register metadata. Reset values, legal enum values, access permissions, reserved-bit rules, clear-on-write behavior, and calibration timing are not encoded here.
- Lane-instance consistency is a dependency: lane-2 and lane-3 raw-lane macros are parallel generated instances, while always-on lane-0 and lane-1 macros follow a related but separate register-bank pattern.

## Risks And Invariants

- Every shift/mask pair must match the hardware field width and offset. A wrong constant compiles cleanly but can corrupt neighboring hardware fields during read-modify-write operations.
- This file appears generated. Manual edits are high risk because repeated lane blocks can differ only by numeric lane prefix while carrying hundreds of similar field names.
- Lane-2 and lane-3 raw-lane blocks should remain structurally consistent where the hardware is symmetric. Any apparent mismatch should be checked against adjacent chunks and source metadata before assuming intentional lane-specific behavior.
- The always-on lane-1 block is incomplete in this range; comparing lane 0 and lane 1 from this chunk alone will produce false gaps.
- Reserved masks are exported beside active field masks. Callers should preserve reserved bits according to register access rules and avoid writing arbitrary values through full-register masks.
- Side-effect fields can be dangerous if treated as passive configuration. IRQ clear fields, calibration request/ack bits, FSM command-start/break controls, DCC bank access, reset controls, and lock bits may trigger transactions or clear hardware state.
- The constants use `L`-suffixed masks and mostly 16-bit layouts. Ad hoc signed arithmetic or incorrect register-width assumptions in consumers can mis-handle high-bit masks such as `0x8000L` or reserved masks such as `0xFFFEL`.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier `RAWLANE2` PCS override fields before `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_OVRD_OUT_1`, including the immediate context for the lane-2 PCS block that this range continues.
- The following chunk contains the rest of `RAWAONLANE1` after `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_ADPT_VGA`, likely continuing CTLE, DFE, fast-flag, calibration, DCC, firmware, signal-detect, and mode fields in the lane-1 always-on pattern.
- Register address macros, base indices, and address-block declarations are outside this shift/mask slice; this chunk alone cannot map a field to an MMIO address.
- Runtime usage sites are outside the header. They are required to determine which raw-lane and always-on-lane fields are actively used during DPCS bring-up, link training, calibration, interrupt handling, power transitions, loopback/test modes, or firmware-assisted adaptation.
- Hardware documentation or generator metadata is needed to resolve valid values, reset defaults, access types, timing requirements, and which `RESERVED_*` fields must be preserved.
