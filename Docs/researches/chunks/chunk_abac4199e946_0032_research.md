# Chunk Research: chunk_abac4199e946_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`, lines 73891-76274.

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header fragment for `DPCSSYS_CR3_RAWLANE*` digital lane registers. It begins mid-definition in the `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK` register, continues through the tail of RAWLANE1 interrupt/PMA/TX/RX/PCS definitions, covers a complete RAWLANE2 register-mask sequence from PCS through PMA/TX/RX/PCS, then enters RAWLANE3 and reaches partway through `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`.

The fragment contains only preprocessor metadata: field shift constants and pre-shifted masks. It does not contain executable code, register offsets, reset values, access attributes, or hardware programming sequences.

## APIs and Entry Points

No C functions, structs, enums, or runtime entry points are defined here. The public interface is a set of generated macros following the usual AMD register-header naming pattern:

- `<register>__<field>__SHIFT` gives the bit offset for a hardware field.
- `<register>__<field>_MASK` gives the field mask already positioned in the register word.
- Comment lines such as `//DPCSSYS_CR3_RAWLANE2_DIG_FSM_FAST_FLAGS` delimit register groups, but do not compile into symbols.

The macros are intended to be consumed with the corresponding offset/address header, for example `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, where matching `ixDPCSSYS_CR3_RAWLANE*...` register addresses are declared. Driver code elsewhere combines these shift/mask constants with MMIO read-modify-write helpers.

## Control Flow

There is no executable control flow. The ordering mirrors the generated hardware register-map order:

- Lines 73891-74347 finish RAWLANE1 definitions visible in this chunk. This begins inside `DIG_IRQ_CTL_IRQ_MASK`, continues through secondary TX interrupt masks, single-bit interrupt status/clear registers, PMA cross-interface override/status registers, TX/RX control status and OCLA registers, ATE PCS override registers, master MPLL loopback control, and final PCS TX/RX override definitions.
- Lines 74348-75432 cover RAWLANE2 from the PCS cross-interface register set through FSM, IRQ, PMA, TX/RX control, and ATE/PCS definitions. This is the most complete lane sequence in the chunk.
- Lines 75433-76274 cover RAWLANE3 from PCS cross-interface TX/RX registers through FSM and IRQ blocks, then into PMA cross-interface registers. The line range ends before `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN` is complete.

The RAWLANE2 and RAWLANE3 sections repeat the same layout pattern: PCS TX/RX interface fields, FSM monitors and fast-state controls, interrupt status/clear/mask fields, PMA handshake/override fields, TX/RX control registers, and ATE/PCS override fields. RAWLANE1 is only partially represented because earlier RAWLANE1 PCS/FSM/IRQ definitions are in the previous chunk.

## State

The state represented by these macros is hardware register state rather than software-owned state.

Interrupt-related state includes RAWLANE1/2/3 RX reset/request/rate/pstate/adaptation interrupts, RX phase-2 calibration interrupts, lane transceiver mode interrupts, RX-to-TX serial loopback interrupts, DCC on-demand interrupts, and TX reset/request interrupts. The `*_IRQ_CLR` groups expose clear bits, and `*_IRQ_MASK` / `*_IRQ_MASK_2` expose mask bits for RX-side and TX-side interrupt sources.

PMA cross-interface state covers lane and supervisor overrides, MPLLA/MPLLB enable and state signals, TX and RX request/reset override values, beacon/async/data-enable override controls, PMA ACK bits, retune request/acknowledge bits, MPHY PWM/termination/asynchronous override controls, and RX adaptation IQ phase-adjust override fields.

TX/RX control state includes TX wait-MPLL-off timing, whether TX P1/P2 states allow RX detection, TX DWORD clock sync, TX DCC continuous calibration status, TX/RX OCLA probe fields, RX fast-startup enable, RX loss-of-signal mask control, RX data-enable override control, and RX off-cancel/adaptation continuous status.

PCS and ATE state includes TX and RX interface override inputs/outputs, PCS input/output visibility, lane-number reporting, RX adaptation ACK and figure-of-merit fields, TX pre/main/post cursor direction fields, reserved PCS words, ATE override enable/value bits, RX equalization delta/IQ override fields, TX/RX termination control overrides, RX phase-2 calibration control, and loopback/AFE/PCS test-facing signals.

FSM state includes override controls, memory address/status monitors, fast-state controls for RX startup/adaptation/AFE/DFE/bypass/reference-level/IQ/power/VCO/common calibration paths, common calibration MPLL/RCAL status, TX DCC flags/status, TX EQ update flags, CR lock indication, and RX IQ phase offset.

## Dependencies

This header fragment depends on external generated and driver conventions:

- Matching register offset macros live outside this file, in the companion DPCS offset header. This chunk only defines field positions.
- Register access helpers in the AMDGPU/DC stack must apply these `*_SHIFT` and `*_MASK` macros when composing or decoding MMIO values. No helper logic is defined in this chunk.
- Correct read/write direction, write-one-to-clear semantics, reserved-bit preservation, and sequencing are defined by hardware documentation and driver code outside this fragment.
- The lane structure is cross-chunk. RAWLANE1 starts earlier than this range, and RAWLANE3 continues after this range.
- The macro namespace is global C preprocessor state. Including this header exposes many thousands of symbols with no type checking or scoping.

## Risks and Edge Cases

- The line range begins inside `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`. The `RX_REQ_IRQ_MSK` and `RX_RATE_IRQ_MSK` shift macros and the register comment are just before the chunk; a consumer looking only at this slice sees their masks but not all matching shifts.
- The line range ends inside `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`. The last visible fields include `RX_PMA_TERM_CTL_R` and `RX_PMA_TERM_CTL_OVRD_EN`, but remaining shifts/masks for that register continue outside the chunk.
- Many registers have paired value/enable fields, for example `*_OVRD_VAL` and `*_OVRD_EN`. Setting a value bit without the matching enable bit, or enabling an override without preserving unrelated fields, can produce no effect or unintended hardware control.
- Interrupt clear registers are represented as ordinary one-bit masks; this header does not encode whether those fields are write-one-to-clear or have other side effects.
- Reserved masks are present throughout the generated output. Software should not infer that reserved bits are safe to write simply because masks are named.
- Some fields span multiple bits with nontrivial placement, such as `RX_PMA_TERM_CTL_R_MASK 0x000000C0L`, RX adaptation maps, FSM status fields, and PCS ATE vectors. Code that assumes all fields are single-bit flags would mis-handle these values.
- RAWLANE2 and RAWLANE3 are highly repetitive. Manual edits or generated drift between lanes would be hard to spot unless compared mechanically against adjacent lane blocks and the offset header.
- The macros use `L`-suffixed constants and do not provide width types. Consumers must use types wide enough for the masks and avoid signedness surprises in generic bit-manipulation code.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of RAWLANE1, including earlier PCS/FSM interrupt groups and the beginning of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`.
- The following chunk is needed for the remainder of `DPCSSYS_CR3_RAWLANE3_DIG_PMA_XF_MPHY_OVRD_IN`, subsequent RAWLANE3 PMA/TX/RX/PCS definitions, and any later CR3 lane/register blocks.
- The corresponding offset declarations for `ixDPCSSYS_CR3_RAWLANE1/2/3_*` are outside this chunk in the generated DPCS offset header.
- Driver call sites that use these masks are outside the range, so the actual programming order for reset, calibration, adaptation, loopback, DCC, interrupt handling, and PMA/PCS override flows is not visible here.
- Hardware access policy for reserved fields, status-only registers, and clear-on-write interrupt bits must be resolved from hardware documentation or adjacent driver code rather than this generated mask header alone.
