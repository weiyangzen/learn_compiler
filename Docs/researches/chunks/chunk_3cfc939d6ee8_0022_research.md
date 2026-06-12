# Chunk Research: chunk_3cfc939d6ee8_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 51047-53461

## Scope

This chunk is a generated-style slice of the DPCS 4.2.3 shift/mask header used by AMD display code. It contains preprocessor definitions only: no functions, structs, enums, global storage, inline helpers, or executable statements.

The range contains 2,149 `#define` lines: 1,076 `__SHIFT` macros and 1,073 `_MASK` macros. It begins in the middle of `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, continues through the tail of RAWLANE0, covers full RAWLANE1 and RAWLANE2 digital PCS/FSM/IRQ/PMA/TX/RX control blocks, and ends inside `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT`.

## APIs And Data Defined

The exported API surface is a large set of C preprocessor constants named:

- `DPCSSYS_CR2_RAWLANE<n>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR2_RAWLANE<n>_<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and masks for indexed DPCS registers whose addresses are defined in the paired offset header, especially `dpcs_4_2_3_offset.h`. Consumers combine these field constants with register offsets through AMD display register helper macros such as `REG_GET`, `REG_UPDATE`, and generated register/mask lists.

Major register groups visible in this chunk:

- RAWLANE0 tail: RX control continuation/status fields (`RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, `UPCS_OCLA`) and PCS override/status fields such as ATE RX/TX overrides, master MPLL loop, VCO/reference load override, RX valid override, and TX override input 2.
- RAWLANE1 complete block: PCS TX/RX input, output, override, adaptation, equalization, lane number, reserved registers, ATE override, RX EQ delta/IQ, TX/RX termination, RX phase calibration, FSM monitor/status/fast-state fields, interrupt request/clear/mask fields, PMA lane/supervisor/TX/RX/MPHY/adaptation fields, and TX/RX control fields.
- RAWLANE2 complete block: the same generated RAWLANE1 pattern, with all names changed to `RAWLANE2`.
- RAWLANE3 start: TX override input, TX override input 1, TX PCS input, and the first five shift definitions for TX override output.

Representative field families include link power/state controls (`PSTATE`, `LPD`, `RATE`, `WIDTH`), MPLL controls (`MPLLA`, `MPLLB`, `MPLL_EN`, master MPLL state/override), reset/request/ack handshakes, detect-RX request/result signals, VBOOST and IBOOST controls, serial/parallel loopback enables, RX loss/adaptation/equalization controls, TX pre/main/post cursor direction fields, DCC status, continuous calibration/adaptation flags, IRQ masks/clear/status fields, PMA TX/RX/supervisor override signals, OCLA enables, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor range also contains no conditional compilation, include directives, or include-guard logic. The only ordering is the generated hardware-register order:

1. Finish a RAWLANE0 RX control register whose shift lines are before this chunk.
2. Finish RAWLANE0 control and PCS override definitions.
3. Define the full RAWLANE1 register-field sequence.
4. Repeat the same sequence for RAWLANE2.
5. Start the RAWLANE3 PCS TX sequence.

Runtime sequencing, polling, delays, and lock ordering are implemented by the display driver code that includes this header and writes the corresponding DPCS registers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware, write hardware, mutate driver objects, or acquire locks.

The constants indirectly affect hardware state when consumers use them to assemble register values. The fields in this range target DPCS raw-lane digital PCS and PMA behavior, including transmitter and receiver reset/request handshakes, link rate/width/power state controls, MPLL enable/state selection, lane loopback, RX loss/adaptation/equalization, TX boosting/equalization, PMA override paths, continuous calibration/adaptation status, and interrupt masking/clearing. Incorrect values here would cause consumers to write the wrong bit positions within otherwise-correct registers.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` supplies the matching `ixDPCSSYS_CR2_RAWLANE*` register offsets. This shift/mask chunk supplies only field layout.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` directly includes both `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`.
- `reg_helper.h` and related AMD display helper macros consume `_MASK` and `__SHIFT` naming conventions to build typed register-field accessors.
- Link encoder/resource code depends on DPCS register tables and mask/shift lists to map logical transmitter lanes to per-lane DPCS registers.
- Hardware register database generation is an external dependency. The source tree shows this as generated ASIC metadata; local code alone does not prove the field layout matches silicon documentation.

## Risks And Invariants

- Boundary risk: line 51047 starts with `_MASK` definitions for `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`; the comment and both `__SHIFT` definitions for this register are immediately before the requested range.
- Boundary risk: line 53461 ends before the rest of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT`, including `RESERVED_15_5__SHIFT` and all masks.
- The expected generated invariant is that each visible field has one `__SHIFT` and one `_MASK`. The visible range is imbalanced by three because both chunk boundaries cut through register definitions.
- RAWLANE1 and RAWLANE2 are highly repetitive. A generation or copy/paste error can be hard to spot because most differences are only lane numbers and register prefixes.
- Reserved masks are part of the public macro set. Consumer code should avoid treating reserved fields as programmable semantics unless hardware documentation says otherwise.
- IRQ clear/status/mask fields must retain their exact bit positions. A wrong mask can clear, miss, or unmask the wrong DPCS lane event.
- PCS/PMA override fields are powerful test/control surfaces. Accidental use of override-enable bits can force reset, request, rate, width, boost, loopback, adaptation, or MPLL state away from normal hardware sequencing.
- This header must stay synchronized with `dpcs_4_2_3_offset.h`; correct bit fields applied to the wrong `ixDPCSSYS_CR2_RAWLANE*` offset would still produce invalid hardware programming.
- Macro names are globally visible after inclusion. Mixing incompatible DPCS ASIC-family shift/mask headers in one translation unit can cause macro redefinition conflicts or wrong field layouts.

## Unresolved Cross-Chunk References

- The start of `DPCSSYS_CR2_RAWLANE0_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL`, including the register comment and `RX_DATA_EN_OVRD_CNT__SHIFT` / `INT_REF_TRCK_CNT__SHIFT`, is before this chunk.
- Earlier RAWLANE0 definitions for PCS TX/RX, FSM, IRQ, PMA, TX control, and RX control setup are outside this chunk.
- The remainder of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` follows this chunk, starting with `RESERVED_15_5__SHIFT` and then its mask definitions.
- Later RAWLANE3 PCS RX, FSM, IRQ, PMA, TX/RX control, and any subsequent file-level definitions are outside this range.
- Actual register offsets, base indices, and address spaces require the paired offset header and DPCS base definitions included by DCN316 resource code.
- Runtime users and sequencing are not visible in this macro-only slice; behavior depends on cross-file register tables and helper macros in the AMD display stack.
