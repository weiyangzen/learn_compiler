# Chunk Research: chunk_84ba146f46f8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 5221-7837

## Scope

This chunk is a generated AMD DCN 3.0.2 register-offset header slice. It contains preprocessor `#define` constants for memory-mapped display registers and their `*_BASE_IDX` segment selectors. It has no C declarations, functions, structs, enums, or executable code.

The range starts inside the `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec` address block and ends inside the first `dce_dc_optc_otg0_dispdec` address block. The visible register span runs from `mmCNVC_CFG2_FCNV_FP_SCALE_B` at offset `0x0fac` through `mmOTG0_OTG_H_BLANK_START_END` at offset `0x1b2b`.

## APIs And Data Defined

- The chunk exposes macro constants consumed by the AMD display driver register-access layer. For each visible register, the normal pattern is one `mm...` offset macro plus one `mm..._BASE_IDX` macro.
- The visible range contains about 1,202 register offset macros and 1,201 complete base-index macros. The mismatch is because the chunk ends at `mmOTG0_OTG_H_BLANK_START_END`; its `_BASE_IDX` pair appears on the next source line outside this chunk.
- DPP instance coverage includes the tail of DPP2 color conversion setup, then complete/mostly complete DPP2, DPP3, and DPP4 blocks:
  - `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, `CM2`, and `DC_PERFMON13`
  - `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`, and `DC_PERFMON14`
  - `DPP_TOP4`, `CNVC_CFG4`, `CNVC_CUR4`, `DSCL4`, `CM4`, and `DC_PERFMON15`
- OPP and output-side coverage includes FMT, DPG, OPPBUF, OPP pipe, and OPP pipe CRC blocks for OPP instances 0 through 4, plus shared OPP top, DSCRM0 through DSCRM4 DSC-forward config registers, `DC_PERFMON16`, ODM0 through ODM4 input registers, and the first OTG0 horizontal timing registers.
- The large `CM2`, `CM3`, and `CM4` sections define color-management register offsets for post-CSC matrices, gamut-remap matrices, bias controls, gamma correction controls, prescale controls, 1D/3D LUT index/data/control paths, output CSC controls, and denormalization/clamp controls.

## Control Flow

There is no direct control flow in this chunk. At compile time, including this header makes the macros available to DCN 3.0.2 driver code. At runtime, the control flow is indirect:

- DCN 3.0.2 resource code includes this header together with `dcn_3_0_2_sh_mask.h`.
- Register helper macros in the display driver concatenate register names and compute MMIO addresses from `DCE_BASE.instance[0].segment[mm..._BASE_IDX] + mm...`, sometimes with an instance offset.
- Higher-level display code then reads, writes, waits on, or updates register fields through helpers such as `dm_read_reg_soc15`, `dm_write_reg_soc15`, `generic_reg_update_soc15`, and block-specific register-list construction macros.

The chunk therefore contributes constants to many possible display paths, but it does not itself decide when CNVC, DSCL, CM, FMT, ODM, OTG, performance-counter, CRC, or DSC-forward registers are accessed.

## State And Data Effects

- The macros have no storage and no runtime state by themselves.
- Their values affect hardware state whenever consuming code writes registers through the computed MMIO addresses.
- `*_BASE_IDX` is part of the address identity, not metadata. Most visible macros use base index `2`, while some earlier VGA-style blocks outside this chunk use other base indices. A correct base index is required to select the correct `DCE_BASE` segment before adding the register offset.
- DPP2/DPP3/DPP4 register groups are instance-specific. Their numeric offsets encode per-pipe register layout, so consumers normally select the right macro family by compile-time block/id macros rather than by a runtime array in this header.
- OPP/FMT/DPG/ODM/DSCRM visible groups follow repeated instance spacing in the offset values, making positional consistency across instances important for multi-pipe display configuration and diagnostics.

## Dependencies

- The file-level include guard and license are outside this chunk; this range depends on the enclosing `#ifndef _dcn_3_0_2_OFFSET_HEADER` region that starts near the top of the file.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header and the paired `dcn_3_0_2_sh_mask.h` header for DCN 3.0.2 register offsets and field masks.
- Field-level dependencies live in `dcn_3_0_2_sh_mask.h`; this chunk only names register addresses, not bit shifts or masks.
- Address calculation depends on display core base-address data such as `DCE_BASE.instance[0].segment[]`, used by SOC15 register helper macros.
- Comparable DCN offset headers (`dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, `dcn_3_0_3_offset.h`, and older DCN/DCE headers) contain matching macro families. These are useful for cross-ASIC comparison but are not included by this file.

## Risks And Invariants

- Generated-header drift is the main risk. Any wrong numeric offset or base index can redirect a register read/write to the wrong display register or segment with little compile-time warning.
- Offset and `_BASE_IDX` pairs must stay together. This chunk visibly violates pair completeness only because of the artificial chunk boundary at line 7837; the next line supplies `mmOTG0_OTG_H_BLANK_START_END_BASE_IDX`.
- Macro names are part of token-pasting APIs. Renaming `mmCNVC_CFG2_*`, `mmDSCL3_*`, `mmCM4_*`, `mmFMT0_*`, `mmODM4_*`, or similar identifiers can break register-list macros even if the numeric value is unchanged.
- Instance-family consistency matters. DPP2, DPP3, and DPP4 define nearly parallel CNVC/DSCL/CM/perfmon blocks; OPP0 through OPP4 and ODM0 through ODM4 repeat with fixed-looking spacing. A missing or shifted entry in one instance can break only that display pipe and be hard to catch in non-exhaustive tests.
- This chunk starts after the beginning of the `CNVC_CFG2` block, so local analysis cannot prove that the visible CNVC_CFG2 section is complete or aligned from its first register.
- The header has no type checking. All consumers see raw integer-like macros, so swapped offsets, copied base indices, or stale generated data may compile cleanly.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec` is before line 5221; earlier CNVC_CFG2 pixel-format, format-control, bias, and scale registers are outside this chunk.
- The `mmOTG0_OTG_H_BLANK_START_END_BASE_IDX` macro and the rest of OTG0 timing/control/status registers continue after line 7837.
- The file-level include guard, the first address blocks, and the final `#endif` are outside this chunk.
- Paired field masks and shifts for all visible registers are in `dcn_3_0_2_sh_mask.h`, not in this chunk.
- The concrete register-list tables and call sites that choose these macros for DPP, OPP, ODM, OTG, DSCRM, and performance-counter programming are outside this header.
- The generator or authoritative register database used to produce this offset header is not visible in this source range.
