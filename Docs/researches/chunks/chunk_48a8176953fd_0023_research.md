# Chunk Research: chunk_48a8176953fd_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 54109-56635

## Scope

This chunk is a generated AMD DCN 3.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or standalone APIs are declared here. The visible definitions describe bit positions and masks for DWB OGAM RAMB, MPC MPCC compositor instances, and MPC MPCC OGAM instances.

The requested range starts in the middle of the wider DWB OGAM RAMB register group and ends at the beginning of the `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` definition, so both ends have cross-chunk context.

## APIs And Data Defined

- Defines `__SHIFT` and `_MASK` constants for the tail of `DWB_OGAM_RAMB_*`: `END_CNTL2_R`, per-channel `OFFSET_{B,G,R}`, and paired region descriptors `REGION_0_1` through `REGION_32_33`.
- Defines six complete MPCC address blocks, `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc5_dispdec`, with repeated register fields for:
  - top/bottom input selection and OPP routing: `MPCC_TOP_SEL`, `MPCC_BOT_SEL`, `MPCC_OPP_ID`;
  - blending control: `MPCC_MODE`, alpha blend mode, premultiplied alpha, active-overlap-only blending, background bits-per-component, bottom gain mode, global alpha, and global gain;
  - stereo/multiplex control: `MPCC_SM_*` enable, mode, frame/field alternation, forced next-frame/top polarity, and current-frame polarity;
  - update locking, top/bottom gains, background RGB/YCbCr components, OGAM memory power controls, and idle/busy/disabled status.
- Defines complete `dce_dc_mpc_mpcc_ogam0_dispdec`, `dce_dc_mpc_mpcc_ogam1_dispdec`, and `dce_dc_mpc_mpcc_ogam2_dispdec` blocks, plus the first part of `dce_dc_mpc_mpcc_ogam3_dispdec`.
- Each complete MPCC OGAM block includes OGAM mode/select/current-state controls, LUT index/data/control registers, RAMA and RAMB piecewise-linear region setup, and gamut-remap coefficient fields.
- RAMA/RAMB region descriptors are encoded in pairs: low region LUT offset at shift `0x0`, low region segment count at `0xc`, high region LUT offset at `0x10`, and high region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Gamut remap coefficient registers pack two 16-bit coefficients per 32-bit register, using shifts `0x0` and `0x10` with masks `0x0000FFFFL` and `0xFFFF0000L`.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow is indirect: display driver code includes this header, selects the appropriate register macro for a DCN 3.0 ASIC path, composes values by shifting and masking fields, and writes or reads MMIO registers through register-access helpers outside this file.

The visible constants participate in several hardware programming flows:

- MPCC composition setup chooses top and bottom inputs, associates the MPCC with an OPP, programs blend mode and alpha/gain behavior, optionally sets background color channels, and checks MPCC status.
- MPCC update-lock fields coordinate when register updates become visible to hardware.
- MPCC OGAM programming selects an OGAM RAM/LUT path, writes LUT indices/data, programs RAMA/RAMB PWL start/end/base/slope/offset/region fields, then may select the active/current OGAM state.
- Gamut remap setup programs coefficient format, mode, and the A/B coefficient banks.

The chunk itself contains only the constants needed by those flows; the sequencing, locking, polling, and error handling are unresolved outside this range.

## State And Data Effects

- The macros do not allocate storage or mutate state.
- When consumed by MMIO write helpers, these constants map software field values onto hardware register bits. Incorrect use can change display-composition state, output-pixel processing, OGAM LUT contents, gamut remap coefficients, update-lock behavior, or MPCC memory power state.
- Status masks such as `MPCC_IDLE`, `MPCC_BUSY`, `MPCC_DISABLED`, `MPCC_UPDATE_LOCKED_STATUS`, current OGAM mode/select, and OGAM memory power state are intended for reads from hardware state rather than local software state.
- RAMA/RAMB A/B banks imply double-buffered or selectable OGAM/gamut data, but this chunk only exposes field locations; the policy for selecting or swapping banks is in consuming code.

## Dependencies

- Depends on the broader generated register-header family for DCN 3.0. This file supplies shift/mask names; sibling headers normally supply register addresses, offsets, and higher-level register lists used by the driver.
- Consuming code likely uses AMDGPU/DC register helpers such as field-setting macros or generated register tables that combine a register address macro with these `__SHIFT` and `_MASK` constants.
- The semantic meaning of values written into fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, `MPCC_GAMUT_REMAP_MODE`, or memory power control fields is not encoded here; it must come from hardware specs or driver-side enums/constants.
- The repeated instance layout assumes that MPCC0-5 and MPCC_OGAM0-3 share identical field packing where corresponding macros have matching shifts and masks.

## Risks And Invariants

- This is generated hardware ABI data. Renaming, deleting, or changing a mask/shift silently breaks register programming rather than producing local compile-time logic errors.
- Line 54109 starts after earlier `DWB_OGAM_RAMB_*` start/end definitions. A merged report must avoid treating the visible DWB RAMB group as complete.
- Line 56635 ends after only the `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B__...START_B__SHIFT` macro. The matching segment shift and masks continue in the next chunk, so `MPCC_OGAM3` is incomplete here.
- MPCC0-5 definitions are highly repetitive. Copy/paste or generator drift in one instance would be easy to miss; consumers may assume field parity across instances.
- Several fields are bit-packed in shared registers. Callers must preserve unrelated bits during read-modify-write operations, especially for control, update-lock, LUT-control, memory-power, region-pair, and gamut-remap coefficient registers.
- Region-pair macros encode two logical regions in one register. Off-by-one region indexing or A/B bank confusion would route LUT offsets or segment counts to the wrong hardware region.
- Masks include `L` suffixed constants and high-bit masks such as `0xFFFF0000L` and `0xFF000000L`; code using signed intermediate types could mis-handle these on unusual compilation targets.

## Unresolved Cross-Chunk References

- The beginning of the `DWB_OGAM_RAMB_*` group is before this chunk, including earlier RAMB start/base/slope and end-control definitions for B/G/R channels.
- The rest of `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` and subsequent `MPCC_OGAM3` RAMB/gamut-remap definitions continue after line 56635.
- Register address definitions corresponding to these masks are outside this chunk, likely in a related DCN 3.0 offset/header file.
- Driver code that consumes these macros, including MPCC topology programming, OGAM LUT loading, gamut remap setup, update locking, status polling, and power-state handling, is outside this source range.
- Hardware documentation or generated metadata defining legal field values and side effects is not visible in this chunk.
