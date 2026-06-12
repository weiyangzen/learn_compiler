# Chunk Research: chunk_d3a1eac5cc02_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 12641-15201

## Scope

This chunk is a generated AMD DCN 3.2 register shift/mask header slice. It contains only preprocessor constants: 2,111 `#define` entries for register-field `__SHIFT` and `_MASK` values. There are no C functions, structs, enums, typedefs, storage objects, conditional branches, or executable statements in this range.

The slice starts inside the `CM1_CM_GAMCOR_RAMB_REGION_28_29` block and ends inside the `MPCC1_MPCC_BG_R_CR` block. Complete semantic coverage for those boundary register families requires adjacent chunks.

## APIs And Data Surface

The public surface exported by this chunk is macro-only. Each visible register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing or extracting a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field in the 32-bit MMIO register value.

The macro names are consumed indirectly by AMD display register-list macros such as `SF(...)`, `TF_SF(...)`, and related mask/shift list initializers. Those lists populate per-block register field tables used by runtime helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT`.

Major visible register groups:

- Tail of DPP1 color-management gamma correction RAMB region and control masks: `CM1_CM_GAMCOR_RAMB_REGION_28_29` through `CM1_CM_TEST_DEBUG_DATA`.
- DPP1 top-level control, reset, CRC, and host-read masks: `DPP_TOP1_DPP_CONTROL`, `DPP_TOP1_DPP_SOFT_RESET`, `DPP_TOP1_DPP_CRC_*`, `DPP_TOP1_HOST_READ_CONTROL`.
- DPP2 CNVC configuration and cursor masks: surface pixel format, format conversion, fixed-point bias/scale, color keyer ranges, alpha 2-bit LUT, pre-dealpha, pre-CSC matrix/bias, pre-degamma, pre-realpha, and cursor control/color fields.
- DPP2 DSCL scaler masks: coefficient RAM selection/data, scaler mode/tap control, filter ratios/init values, black color, update/autocal, overscan, blanking, recout/MPC size, line-buffer format/memory, memory power, status, and output-buffer control.
- DPP2 color-management masks: post-CSC, gamut remap, bias, gamma correction control/LUT/RAM A and RAM B regions, HDR multiplier, memory power, dealpha, coefficient format, and test/debug fields.
- DPP2 top-level control/reset/CRC/host-read masks.
- DPP3 CNVC, cursor, DSCL, color-management, and top-level DPP masks mirroring the DPP2 families with instance prefix `2` changed to `3`.
- Beginning of MPC MPCC masks: complete `MPCC0` top/bottom selection, OPP selection, blending control, stereo/multiview control, update lock, gain, movable color-management location, background color, output-gamma memory power, and status; partial `MPCC1` through `MPCC1_MPCC_BG_R_CR`.

## Control Flow

There is no control flow inside the chunk. Runtime control flow is created by downstream display code that includes this header and uses the generated constants to manipulate MMIO fields.

Typical downstream flow inferred from nearby AMD display code:

1. A DCN 3.2 component header builds a register address list and a mask/shift list for a hardware block instance.
2. Constructor/resource code binds those lists to DPP, DSCL, CM, CNVC, or MPC/MPCC objects.
3. Display programming paths call register helper macros such as `REG_UPDATE`, `REG_SET_*`, `REG_GET`, or `REG_WAIT`.
4. The helper uses the corresponding mask and shift constants to merge field values into MMIO writes or extract field values from MMIO reads.

The visible masks support several runtime workflows: pixel format conversion, cursor composition, scaler setup, line-buffer and LUT memory power sequencing, gamma/LUT programming, color matrix setup, CRC capture, DPP clock/reset controls, and MPCC plane blending/composition.

## State

This chunk defines compile-time constants only. It has no mutable state and no storage allocation.

The hardware state represented by the constants includes:

- DPP clock gating, dynamic gating, soft reset, CRC control/status, and host read throttling.
- CNVC state for surface pixel format, alpha-plane enable, channel crossbar selection, color key ranges, pre-CSC coefficients, and cursor mode/position/format.
- DSCL state for scaler taps, coefficients, ratios, initial phases, overscan, output size, line-buffer format, memory power force/disable/status fields, and output-buffer power mode.
- CM state for post-CSC/gamut matrices, gamma correction LUT selection/data/control, RAMA/RAMB piecewise-linear region layout, HDR multiplier, memory power, dealpha, and debug index/data.
- MPCC state for plane topology, alpha/global gain blending, stereo/multiview polarity, update locks, movable CM location, background color, output gamma memory power, and idle/busy/disabled status.

Correctness depends on the exact bit positions and masks matching the DCN 3.2 hardware register specification and the companion address header.

## Dependencies

Direct dependencies are preprocessor-level:

- The include guard and file-level generated-register convention established earlier in `dcn_3_2_0_sh_mask.h`.
- Companion register address definitions from the matching DCN 3.2 headers, commonly included as `dcn_3_2_0_offset.h` or related generated address files.
- AMD display register helper macros and list builders in the DC stack, including `SF`, `TF_SF`, `SRI`, `SRII`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT`.
- DCN display components that include this header, including DPP, MPC/MPCC, resource, IRQ, GPIO, clock-manager, DMUB, and GMC setup code for DCN 3.2 hardware.

The chunk also depends on naming consistency with adjacent generated headers for other ASIC versions. Similar macro names appear in DCN 2.x, 3.5, and 4.x headers, but bit layouts can differ across versions.

## Risks

- Generated-header drift is high impact. A wrong `_SHIFT` or `_MASK` can silently program the wrong hardware bits and cause display corruption, blanking, bad scaling/color output, incorrect CRCs, or power-state hangs.
- Boundary incompleteness matters for research and validation. This chunk starts mid-register-family and ends mid-`MPCC1`; checking only this chunk cannot prove complete instance coverage.
- Instance repetition is easy to review incorrectly. DPP2 and DPP3 blocks are mostly parallel, but a single prefix, mask, or field-position mismatch can affect only one pipe.
- Register-helper coupling is strict. Downstream `SF(...)` list entries assume exact macro spellings; renaming or deleting a macro is a compile-time failure, while changing a numeric value is a runtime hardware bug.
- Memory power fields are especially sensitive because downstream code may poll status fields after forcing or disabling memories. Incorrect masks can cause waits to time out or leave LUT/line-buffer memories in the wrong state.
- CRC and debug/test fields may be used for validation rather than normal display output; bugs there can hide or misreport display pipeline failures.

## Unresolved Cross-Chunk References

- Lines before 12641 contain the start of the `CM1_CM_GAMCOR_RAMB_REGION_28_29` block and earlier DPP1 CM state. The first complete visible boundary in this chunk is `CM1_CM_GAMCOR_RAMB_REGION_30_31`.
- Lines after 15201 complete `MPCC1_MPCC_BG_R_CR`, then continue with `MPCC1` remaining background, memory-power, and status fields plus later MPCC instances.
- The matching register address macros are outside this chunk and must be correlated with these masks for any full register programming map.
- The downstream DPP and MPC mask-list macros that select subsets of these fields live outside this generated header, so this chunk alone does not identify every field that is actually referenced by DCN 3.2 runtime code.
- The final per-file merged report should connect this chunk with adjacent chunks covering the rest of DPP1, MPCC1+, and any DCN 3.2-specific mask-list definitions.
