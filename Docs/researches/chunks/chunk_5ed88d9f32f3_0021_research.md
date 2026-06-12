# Chunk Research: chunk_5ed88d9f32f3_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 49310-51818

## Scope

This chunk is a generated DCN 3.0.2 ASIC register shift/mask header segment. It contains C preprocessor constants for MPC/MPCC display color and composition hardware. The range starts on the trailing mask for `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17`, completes most of `MPCC_OGAM3` RAMA/RAMB and gamut-remap fields, defines the full visible `MPCC_OGAM4` output-gamma block, then covers MPC configuration, output CSC/denorm programming, and much of the MPC RMU shaper/3D LUT register field map through `MPC_RMU1_SHAPER_RAMB_REGION_30_31`.

The chunk has 2107 `#define` entries: 1053 `__SHIFT` constants and 1054 `_MASK` constants. The extra mask is caused by the line-range boundary beginning after the matching shift definitions for one `MPCC_OGAM3` RAMA field.

## APIs and Data Exposed

- Exposes only preprocessor register-field constants. There are no functions, structs, enums, global objects, or executable statements in this chunk.
- `MPCC_OGAM3` fields include output-gamma RAMA regions 18-33, full RAMB start/slope/base/end/offset fields for B/G/R channels, RAMB regions 0-33, gamut remap coefficient format/mode, and A/B coefficient pairs `C11_C12` through `C33_C34`.
- `MPCC_OGAM4` fields include OGAM control, LUT index/data/control, RAMA and RAMB start/end/offset/region fields, and the same gamut remap coefficient format/mode plus A/B coefficient pairs.
- `MPC` configuration fields include clock gating/test clock selection, soft resets for MPCC0-4 plus SFR/SFT blocks and whole MPC reset, CRC control/source/result registers, perfmon enable, bypass background color registers, host-read throttle, DPP/OPP/MPCC/DWB pending status bits, five vupdate lock sets, and `MPC_DWB0_MUX`.
- `MPC_OUT0` through `MPC_OUT4` fields include output mux selection/status, denorm mode/clip/rounding controls, denorm clamp values, output CSC coefficient format, CSC mode, and 3x4 matrix coefficient pairs split into A and B register banks.
- `MPC_RMU` fields include RMU0/RMU1/RMU2 mux selection/status and memory power control bits, plus RMU0 and RMU1 shaper controls, shaper LUT index/data/write-enable fields, RAMA/RAMB shaper region programming, and 3D LUT controls visible for RMU0. RMU1 is visible through its RAMB region 30-31 definitions.

These macros are part of the generated register access surface consumed by AMDGPU display code. Typical callers combine these masks and shifts with register address definitions from adjacent generated headers and with DC register read/modify/write helpers.

## Control Flow

There is no runtime control flow in this header slice. The effective behavior is compile-time field packing:

- Write paths select a register field, shift a value into place, mask it, and combine it with other fields before programming display hardware.
- Read paths apply the masks and shifts to decode hardware state such as mux status, CRC status, pending update state, current gamma/3D LUT mode, memory power state, or LUT readback data.
- The visible hardware programming flow implied by the macro order is: MPCC OGAM LUT and region setup, gamut remap setup, global MPC reset/status/CRC control, output mux/denorm/CSC setup, then RMU shaper and 3D LUT setup.

## State and Invariants

- The chunk itself is stateless. It describes hardware register state but stores no runtime state.
- Most fields appear as a `__SHIFT` and `_MASK` pair with identical base names. The known exception inside this range is the first line, a boundary-only `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17__MPCC_OGAM_RAMA_EXP_REGION17_NUM_SEGMENTS_MASK` whose matching shifts and sibling masks are earlier in the file.
- Repeated gamma/shaper region registers follow a stable packing pattern: even region LUT offset at shift 0 with mask `0x000001FFL`, even region segment count at shift `0xc` with mask `0x00007000L`, odd region LUT offset at shift `0x10` with mask `0x01FF0000L`, and odd region segment count at shift `0x1c` with mask `0x70000000L`.
- Per-channel start controls commonly use 18-bit start values at shift 0 and 7-bit start segment values at shift `0x14`. Offset fields are usually 19-bit values. Coefficients and clamp pairs commonly split lower and upper 16-bit halves.
- MPC instance ranges assume five MPCC/DPP/OPP-facing slots in several status/reset groups (`0` through `4`), while RMU mux/memory power control exposes RMU0 through RMU2.
- Repetition across `MPCC_OGAM3`/`MPCC_OGAM4`, `MPC_OUT0`-`MPC_OUT4`, and `MPC_RMU0`/`MPC_RMU1` is an important generated-header invariant; consumers may rely on parallel names having parallel bit layouts.

## Dependencies

- Depends on neighboring generated DCN 3.0.2 register headers for register offsets, base addresses, and index macros. This file supplies bit positions and masks only.
- Depends semantically on the DCN 3.0.2 ASIC register specification that generated these constants. The header does not define legal enum values for fields such as mux selections, LUT modes, CRC source selection, CSC mode, denorm mode, or memory power state.
- Consumed by AMDGPU DRM display code under `drivers/gpu/drm/amd`, especially MPC/MPCC programming paths for output gamma, gamut remap, blending/composition routing, CRC capture, output color-space conversion, RMU shaper LUTs, and 3D LUT programming.
- Cross-file register helpers are expected to handle read/modify/write sequencing, locking, update timing, and any hardware-specific delays. None of that behavior is represented in this chunk.

## Risks

- Manual edits are high risk because a wrong shift or mask can silently corrupt display color programming, routing, reset behavior, CRC capture, memory power control, or LUT contents.
- Generated repetition makes local visual review weak: a copy/generator offset error can look plausible while targeting the wrong instance, channel, or bit range.
- Several masks set high bits, including `0x80000000L`, `0xFFFF0000L`, `0xFFFFFFFCL`, and `0xFFFFFFFF`-style patterns elsewhere in this family. Consumers should use the unsigned register types expected by the AMDGPU register helpers.
- Boundary-truncated definitions should not be validated from this chunk alone. The first visible macro is only the tail of an `MPCC_OGAM3` RAMA region definition, and the range ends before `MPC_RMU1_SHAPER_RAMB_REGION_32_33`.
- Field names expose hardware concepts but not valid value ranges beyond bit width. Incorrect values for muxes, LUT modes, CSC modes, memory power controls, or segment counts may still fit the mask while being invalid for hardware.

## Unresolved Cross-Chunk References

- The matching `__SHIFT` constants and earlier masks for `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17` are before line 49310.
- Earlier `MPCC_OGAM3` OGAM control, LUT, RAMA start/end/offset, and RAMA regions 0-17 are outside this chunk.
- Later `MPC_RMU1_SHAPER_RAMB_REGION_32_33` fields, RMU1 3D LUT fields, and any following RMU2 or downstream register groups are after line 51818.
- Actual register address macros and any generated register lists are not included in this shift/mask chunk.
- Driver code that interprets these fields and enforces update ordering, lock sequencing, and legal enum values is outside this header slice.
