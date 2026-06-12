# Chunk Research: chunk_12775b9658da_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 2679-5220

## Scope

This chunk is a middle slice of the AMD DCN 3.0.2 generated register-offset header. It contains only preprocessor constants: `mm...` register-address macros and their matching `..._BASE_IDX` macros. There are no C declarations, functions, structs, enums, or executable statements in the requested range.

The range starts inside the HUBP2 block that began before line 2679 and ends inside the DPP2 `CNVC_CFG` block that continues after line 5220. Most complete content in this slice covers display pipe instances 2 through 5 for HUBP/HUBPREQ/HUBPRET/cursor/perfmon registers, then DPP instances 0 and 1, plus the start of DPP instance 2.

## APIs And Data Defined

- The chunk exports compile-time macro names that act as the register-address API for DCN302 resource construction and lower-level register helpers.
- Each usable register has two related macros: an address macro such as `mmHUBPREQ2_DCSURF_SURFACE_PITCH` and a base-index macro such as `mmHUBPREQ2_DCSURF_SURFACE_PITCH_BASE_IDX`.
- The visible base-index values are `2` for all macros in this chunk, except the chunk starts with a continuation line from a previous block whose base address comment is outside the range.
- Address block comments group the macros by hardware unit and instance. Visible complete or partial groups include:
  - HUBP2 continuation: request-size, control, clock, VMPG, debug, and measure-window macros at lines 2679-2693.
  - HUBPREQ2, HUBPRET2, CURSOR0_2, and DC_PERFMON8 at lines 2698-2943.
  - HUBP3, HUBPREQ3, HUBPRET3, CURSOR0_3, and DC_PERFMON9 at lines 2948-3237.
  - HUBP4, HUBPREQ4, HUBPRET4, CURSOR0_4, and DC_PERFMON10 at lines 3242-3531.
  - HUBP5, HUBPREQ5, HUBPRET5, and CURSOR0_5 at lines 3536-3803.
  - DPP0 top, CNVC config/current cursor, DSCL scaler, CM color-management, and DC_PERFMON11 at lines 3807-4494.
  - DPP1 top, CNVC config/current cursor, DSCL scaler, CM color-management, and DC_PERFMON12 at lines 4499-5186.
  - DPP2 top and the beginning of CNVC_CFG2 at lines 5191-5220.
- The largest groups in this chunk are the `CM0_*` and `CM1_*` color-management sections, each with 500 macro lines. These include gamut remap, post CSC, gamma correction RAM A/B regions, blend gamma, shaper LUT/RAM, 3D LUT, memory power, and debug index/data registers.
- HUBPREQ instance groups each contain 162 macro lines and define surface pitch/address/meta-address, flip control/status, TTU/QoS, VM aperture/TLB, blanking, destination, prefetch, vblank, flip, nominal, delivery, cursor, and memory-power registers.

## Control Flow

This range has no direct runtime control flow. Its control effect is compile-time macro expansion:

- `dcn302_resource.c` includes `dcn/dcn_3_0_2_offset.h` and uses register-list macros to populate static register tables for DCN302 hardware blocks.
- The HUBP path uses `HUBP_REG_LIST_DCN30(id)` through `hubp_regs(id)` to construct per-instance `struct dcn_hubp2_registers` entries. For `id` values visible here, `SRI(..., HUBPREQ, id)` and related macros resolve to names such as `mmHUBPREQ2_DCN_DMDATA_VM_CNTL` and their base-index companions.
- The DPP path uses `DPP_REG_LIST_DCN30(id)` through `dpp_regs(id)` to construct `struct dcn3_dpp_registers` entries. For instances visible here, `SRI(..., CM, id)`, `SRI(..., CNVC_CFG, id)`, `SRI(..., DSCL, id)`, `SRI(..., DPP_TOP, id)`, and `SRI(..., CNVC_CUR, id)` resolve to macros such as `mmCM1_CM_CONTROL`, `mmCNVC_CFG1_PRE_DEGAM`, and `mmDPP_TOP2_DPP_CONTROL`.
- At runtime, DC register helper code reads or writes the addresses embedded in those static tables. The sequencing, validation, masking, and field updates are outside this chunk.

## State And Data Effects

- The chunk defines no storage and mutates no state by itself.
- It contributes constant register addresses and base-index selectors that become part of static register-table initializers in compiled driver code.
- Incorrect values here would affect hardware state indirectly by making register helper calls target the wrong MMIO offset or wrong base-address space.
- The macro naming encodes instance identity. For example, `HUBPREQ2`, `HUBPREQ3`, `HUBPREQ4`, and `HUBPREQ5` are separate display-pipe register sets with repeated field families and different numeric offsets.
- The repeated blocks establish positional and naming invariants used by generic per-instance register-list macros. A missing or renamed macro can become a compile-time failure; a wrong numeric literal can compile successfully but direct runtime MMIO to the wrong register.

## Dependencies

- The file-level include guard and license header are outside this line range but apply to the whole header.
- The direct DCN302 consumer found in this subset is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which includes this offset header alongside `dcn_3_0_2_sh_mask.h`.
- Register-list macro definitions are outside this file, especially `HUBP_REG_LIST_DCN30` in `display/dc/hubp/dcn30/dcn30_hubp.h` and `DPP_REG_LIST_DCN30` in `display/dc/dpp/dcn30/dcn30_dpp.h`.
- Field shift/mask dependencies live in the sibling generated header `dcn_3_0_2_sh_mask.h`. The address macros in this chunk are useful only when matched with compatible field masks.
- The macro names follow AMD display naming conventions consumed by helper macros such as `SRI`, `HUBP_SF`, and `TF_SF`; those helper definitions and the target register structs are outside this chunk.
- Many offsets mirror nearby DCN generation headers, but this chunk must be treated as DCN 3.0.2-specific because some numeric offsets differ across versions.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. Line 2679 is a continuation of the preceding HUBP2 block, and line 5220 is inside the `CNVC_CFG2` block; a merge step must combine this with neighboring chunk reports to understand the complete file.
- The header is generated-style data. Manual edits are risky because the visible macros must stay synchronized with hardware register specifications, the sibling shift/mask header, and the register-list macros that reference them.
- Address/base-index pairs are an invariant. Every visible address macro should retain a matching `_BASE_IDX` macro; dropping either side breaks `SRI`-style initializers.
- Instance repetition is an invariant. HUBP/HUBPREQ/HUBPRET/CURSOR/PERFMON blocks repeat across instances with predictable but not always trivially computed offsets. Automated refactors should not assume every instance can be generated by adding a fixed stride without checking the hardware tables.
- CM color-management blocks are dense and high impact. Errors in gamma, gamut, shaper, blend, or 3D LUT offsets may only appear as display color corruption, power-management faults, or difficult-to-diagnose hardware programming failures.
- DPP2 is partial in this chunk. Any local analysis that says DPP2 lacks later CNVC, DSCL, or CM registers would be a chunk-boundary artifact, not a file-level fact.

## Unresolved Cross-Chunk References

- The beginning of the HUBP2 block, including its `addressBlock` comment and earlier surface/viewport macros, is before line 2679.
- The remainder of `CNVC_CFG2` and later DPP2/DPP3/DPP4 blocks are after line 5220.
- The file-level include guard closing, later register families, and any final macro coverage are outside this chunk.
- The sibling `dcn_3_0_2_sh_mask.h` must be checked separately to verify that all field masks and shifts align with these register addresses.
- Runtime behavior of the register tables is in DCN302 resource creation and block implementation files outside this header; this chunk only exposes the offset constants those implementations consume.
