# Chunk Research: chunk_b558fb1dedaa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 1-2372

## Scope

This chunk is the opening section of the generated AMD DCN 3.2.1 register shift/mask header. It contains the AMD license, the file include guard `_dcn_3_2_1_SH_MASK_HEADER`, and generated `#define` constants for hardware register fields. There are no C functions, structs, enums, variables, inline helpers, includes, or executable statements in this range.

The visible range contains 2,173 `#define` lines: 1 include-guard define, 1,094 `__SHIFT` field-position macros, and 1,078 `_MASK` field-mask macros. The field macros cover 164 visible register names. The chunk starts at the beginning of the file and ends in the middle of the `OTG2_INTERRUPT_DEST` register group, so the last register is incomplete in this chunk.

## APIs And Data Defined

The exported API is a preprocessor macro namespace consumed by AMDGPU display register helper code:

- `REGISTER__FIELD__SHIFT` gives the low-bit position of `FIELD` inside a hardware register.
- `REGISTER__FIELD_MASK` gives the bit mask for that same field.
- Register comments such as `//DENTIST_DISPCLK_CNTL` and address-block comments group the generated constants by hardware block.

Major register domains in this chunk:

- `dce_dc_dccg_dccg_dfs_dispdec`: starts with `DENTIST_DISPCLK_CNTL`, defining DISPCLK and DPPCLK divider/change handshake fields.
- `dce_dc_dccg_dccg_dispdec`: the largest part of the chunk, covering DCCG clock control and gating. Visible groups include PHY PLL pixel-clock resync controls for PHY A-E, DP/DTB/DSC/DPP/audio DTO phase/modulo controls, DP stream and HDMI stream clock selection/enables, DPREFCLK/REFCLK/DISPCLK/SOCCLK/DPPCLK clock-gate turn-on/off delay fields, DCCG gate-disable registers, GTC and DS DTO controls, DTBCLK pixel-rate controls, OTG pixel-rate controls for OTG0-OTG3, DCCG soft reset, VSYNC counter/latch controls, symbol clock controls, and DMCUB clock source selection.
- `dce_dc_dmu_rbbmif_dispdec`: RBBM interface timeout, status, interrupt status, timeout-disable, and status-flag fields. These include timeout client bitmaps, timeout address/op/status/ack fields, and invalid-access flags.
- `dce_dc_dmu_ihc_dispdec`: display interrupt and interrupt-destination surfaces. Visible groups include GPU timer start-position fields for V update/startup/ready/flip/V update no lock/flip away, `DISP_INTERRUPT_STATUS` plus `CONTINUE` through `CONTINUE25`, and destination routing registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, MPC, OPTC, and OTG0-OTG2.

Several visible register patterns are repeated by instance:

- `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL` repeats resync enable, deep-color DTO status/control, and pixel-clock enable fields.
- `OTG[0-3]_PIXEL_RATE_CNTL`, `DP_DTO[0-3]_*`, `DPPCLK[0-3]_DTO_PARAM`, `DTBCLK_DTO[0-3]_*`, and `DCCG_VSYNC_OTG[0-5]_LATCH_VALUE` expose per-pipe/per-clock-instance field maps.
- `DISP_INTERRUPT_STATUS_CONTINUE*` maps a long interrupt status chain, with bit 31 used as a continue indicator in many groups.
- `*_INTERRUPT_DEST` groups route display interrupts to destinations on a per-source basis.

## Control Flow

There is no runtime control flow in this chunk. It has no branches, loops, macro functions, conditional compilation blocks, or include-order logic beyond the header guard.

The only ordering is generated register-map order:

1. License and include guard.
2. DCCG DFS display-clock divider and change status fields.
3. DCCG display clock, reference clock, DTO, stream clock, gate-disable, soft-reset, and VSYNC counter/latch fields.
4. RBBMIF timeout/status/interrupt fields.
5. DMU IHC GPU timer, interrupt status chain, and interrupt destination fields.
6. Start of the `OTG2_INTERRUPT_DEST` destination field group.

Runtime sequencing, polling, interrupt acknowledgment, clock programming, and MMIO read/modify/write behavior are implemented in AMDGPU/DCN consumer code that includes this header together with the companion offset header.

## State And Data Effects

This chunk has no direct software or hardware side effects. It does not read or write MMIO, allocate memory, mutate driver state, acquire locks, or emit code by itself.

The constants indirectly describe hardware state that consumers can read or write:

- Clock divider/change state for DISPCLK and DPPCLK.
- Pixel clock and stream clock routing/enables for PHY PLLs, DP streams, HDMI stream clock, symbol clocks, DTBCLK, DSCCLK, DPPCLK, and audio DTOs.
- Clock-gating disable bits and clock-gate timing delays for many DCCG-managed clock roots.
- DCCG soft-reset bits for clock domains and DTO paths.
- GPU timer start positions and VSYNC counter/latch controls used by display timing and interrupt logic.
- RBBMIF timeout status, timeout-disable masks, invalid access flags, and timeout interrupt acknowledgment fields.
- Display interrupt status bits and destination-routing bits for DCCG, DMU/DMCUB, DCPG, MMHUBBUB, WB, DCHUB/HUBP, MPC, OPTC, and OTG interrupt sources.

Incorrect masks or shifts would usually compile successfully if macro names still exist, but consumers could program the wrong bit, fail to detect or clear a hardware event, misroute an interrupt, gate an active clock, or poll the wrong status field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h` supplies the matching register address/base macros. This `_sh_mask` header only supplies field layout.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes both `dcn_3_2_1_offset.h` and this file. In that consumer, generated shift/mask names are expanded into structures such as `dccg_shift` and `dccg_mask` through list macros like `DCCG_MASK_SH_LIST_DCN32(__SHIFT)` and `DCCG_MASK_SH_LIST_DCN32(_MASK)`.
- AMD display register helper conventions in `reg_helper.h` and related DCN object headers depend on token-pasting register and field names into the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings used here.
- Higher-level DCN 3.2/3.2.1 code supplies semantic sequencing for clock programming, DTO setup, interrupt handling, RBBMIF timeout handling, and power/clock gating. The legal values, reset values, access types, write-one-to-clear behavior, and timing requirements are not encoded in this header.
- The source appears generated from AMD register metadata. The generator or hardware register database is the authoritative dependency for bulk correctness and regeneration.

## Risks And Invariants

- The generated invariant is that each field should have a matching `__SHIFT` and `_MASK` macro with compatible bit position and width. This chunk's counts are unbalanced because the line range ends inside `OTG2_INTERRUPT_DEST`.
- Macro spelling is part of the API. Fields whose hardware names contain `MASK`, `STATUS`, `ACK`, `DEST`, or `CONTINUE` produce names that can look redundant but must be used exactly.
- Many clock-control groups use repeated instance suffixes and near-identical field names. Copying a `DP_DTO`, `DPPCLK`, `DTBCLK`, `OTG`, `PHYPLL`, or `SYMCLK` macro from the wrong instance would silently target a different clock path.
- Gate-disable and soft-reset fields are high risk because a wrong bit can disable an active display clock, hold a block in reset, or prevent clock-gating power behavior.
- DTO phase/modulo and divider fields are dense multi-bit values. Callers must apply both the mask and shift and must validate values elsewhere; these macros do not enforce range or unit semantics.
- Interrupt status, destination, mask, clear, and acknowledgment concepts are close in name but semantically different. Confusing status bits with destination bits or timeout ACK fields can leave interrupts stuck, route them incorrectly, or clear/report the wrong event.
- `DISP_INTERRUPT_STATUS_CONTINUE*` groups form a chained status surface. Missing a continue bit or using a field from the wrong continuation register can hide later interrupt sources.
- Full-width fields such as DTO increment/modulo, GPU timer read, and latch values use `0xFFFFFFFFL`; callers must know whether writes are legal and whether values are latched, sticky, or read-only from hardware documentation or consumer code.
- Local edits to this generated header are fragile. Manual changes may be overwritten by regeneration and are hard to review because most errors are single-bit constants.

## Unresolved Cross-Chunk References

- `OTG2_INTERRUPT_DEST` starts at line 2352 and is incomplete at this chunk boundary. Lines 2373 and later contain the remaining masks for the fields whose shifts are visible here, and following chunks continue with `OTG3_INTERRUPT_DEST`.
- The file-level `#endif` for `_dcn_3_2_1_SH_MASK_HEADER` is outside this chunk, so this range alone does not show the complete guarded header.
- Register offsets and base-index definitions for all names in this chunk are outside this source file in the companion offset header.
- Active use sites for many field macros are outside this chunk in DCN/DCCG, resource, interrupt, clock-manager, and register-helper code.
- Access semantics such as read-only, write-one-to-clear, sticky status, reset value, reserved-bit preservation, and required clock/interrupt sequencing are not visible in this generated shift/mask slice.
