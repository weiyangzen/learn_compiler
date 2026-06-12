# Chunk Research: chunk_777145be6bf1_0056

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 134583-137008

## Scope

This chunk is a generated AMD DCN 4.1.0 ASIC register bitfield header slice. It defines C preprocessor constants for register field shifts and masks under the `DPCSSYS_CR3_RAWLANE*` namespace. There are no functions, structs, enums, executable statements, or direct MMIO operations in this range; the public surface is entirely `#define` symbols used by other display-driver register access helpers.

The range starts in the middle of the RAWLANE0 register set at `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_PSTATE_IRQ` and ends in the first fields of `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN`. It therefore contains partial lane blocks at both boundaries and one complete lane-shaped block for RAWLANE1.

## APIs And Exports

The exported API is a set of macro pairs following the pattern:

- `DPCSSYS_CR3_RAWLANE<N>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR3_RAWLANE<N>_<BLOCK>_<REGISTER>__<FIELD>_MASK`

Visible register groups include:

- RAWLANE0 tail: interrupt control, PMA transfer override/input/output registers, TX/RX control status, PCS ATE override and PCS transfer registers.
- RAWLANE1: PCS transfer and ATE override registers, lane number/reserved fields, RX equalization and termination controls, FSM override/status/fast-state flags, IRQ status/clear/mask registers, PMA transfer controls, TX/RX control status, and PCS ATE/override registers.
- RAWLANE2 beginning/middle: PCS transfer and ATE override registers, RX equalization and termination controls, FSM status/fast-state flags, IRQ status/clear/mask registers, PMA transfer controls, and the beginning of MPHY override input fields.

Most single-bit status/control registers define a functional bit at shift `0x0` with mask `0x0001L`, followed by a reserved mask such as `0xFFFEL`. Wider 16-bit control/status registers define consecutive fields with masks from `0x0001L` through high bits, commonly reserving unused upper ranges.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow lives in consumers that combine these constants with register read/modify/write helpers, for example:

- compute a field value by shifting by the `__SHIFT` macro;
- isolate or update a field using the corresponding `_MASK`;
- preserve reserved bits by masking only named fields;
- enable, clear, or query interrupt bits through lane-specific IRQ registers.

The macro organization mirrors hardware register layout rather than software execution order. Repeated RAWLANE blocks suggest that higher-level driver logic can apply the same programming sequence to multiple physical lanes by selecting the lane-specific register address definitions from neighboring parts of the header and using these matching mask definitions.

## State Model

The state represented here is hardware register state, not C object state. Important visible categories are:

- IRQ state: RX reset/request/rate/pstate/adaptation, phase-2 calibration request/disable, lane transceiver mode, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request status/clear/mask fields.
- PMA transfer/override state: MPLLA/MPLLB lane and supervisor states, TX/RX request/reset overrides, TX beacon and async controls, TX/RX PMA data enable overrides, PMA acknowledge bits, lane retune request/ack, and MPHY PWM fields.
- PCS transfer/override state: ATE TX/RX override fields, PCS TX/RX input and output handshake/status fields, adaptation acknowledge/FOM, TX pre/main/post direction fields, lane number, equalization override, termination control, and phase-2 calibration fields.
- FSM state: override controls, memory address/status monitors, fast-state indicators for RX startup/adapt/calibration/power/VCO paths, common calibration status, continuous adaptation/calibration flags, CR lock, TX DCC flags/status, OCLA fields, TX EQ update flag, RCAL status, and RX IQ phase offset.

Many fields are write-enable/value pairs, such as `*_OVRD_VAL` plus `*_OVRD_EN`. Consumers must treat these pairs as coupled state: setting an override value without the corresponding enable bit generally has no effect, while enabling an override with an unintended value can force hardware behavior.

## Dependencies

This chunk depends on the rest of the same generated ASIC header family for:

- register address macros corresponding to these shift/mask names;
- adjacent shift/mask definitions before line 134583 and after line 137008;
- naming consistency across RAWLANE0/1/2 and likely other lanes;
- common AMD display register helper macros that consume `__SHIFT` and `_MASK` constants.

It has no direct include dependency in the visible lines. Its practical dependency is textual inclusion by AMDGPU DCN code that uses these symbols during compilation. A missing or renamed macro in this header would surface as compile-time failures in consumers; an incorrect numeric mask or shift would compile but can corrupt hardware register programming.

## Risks

- Boundary incompleteness: the chunk begins after the start of RAWLANE0 and ends mid-register for RAWLANE2 `DIG_PMA_XF_MPHY_OVRD_IN`; complete semantics require neighboring chunks.
- Copy-generation drift: RAWLANE1 and RAWLANE2 mostly repeat lane-local definitions. A single shifted mask mismatch between lanes would be hard to detect by syntax alone and could affect only one physical lane.
- Reserved-bit handling: many registers expose `RESERVED_*` masks. Consumers should avoid writing reserved fields unless the surrounding hardware programming sequence explicitly requires preserving full register values.
- Interrupt clear semantics: `*_IRQ_CLR` fields are usually write-sensitive hardware bits. Using generic read/modify/write patterns without knowing write-one-to-clear or write-zero-to-clear behavior can drop or retrigger interrupts.
- Override enable/value coupling: fields named `*_OVRD_EN` and `*_OVRD_VAL` can force PMA/PCS/TX/RX behavior. Incorrect masks here could disable normal hardware negotiation, calibration, loopback, or data enable sequencing.
- Numeric literal width: masks use `L` suffix and 16-bit-looking values. Consumers should avoid assuming 32-bit field widths from the C type alone; the effective hardware fields in this slice are mostly 16-bit.

## Unresolved Cross-Chunk References

- The register address definitions for these mask names are not visible in this chunk and should be resolved elsewhere in `dcn_4_1_0` ASIC register headers.
- RAWLANE0 definitions before `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_PSTATE_IRQ` are outside this range; earlier RAWLANE0 PCS/FSM/IRQ fields may establish the full repeated lane template.
- RAWLANE2 `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN` continues after line 137008, so its full field list and masks are incomplete here.
- RAWLANE3 or later lane definitions, if present, are outside this chunk and are needed to verify lane-to-lane symmetry across the complete file.
- Consumer code that maps these macros into actual register programming flows is not visible; behavioral meaning is inferred from macro names and common AMD register-mask conventions.
