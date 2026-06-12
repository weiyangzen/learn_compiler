# Chunk Research: chunk_31c5c3c74faf_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 1-2678

## Scope

This chunk covers the beginning of the AMD DCN 2.0.0 ASIC register offset header. It contains the license block, include guard, and the first generated register-offset tables through the start of the HUBP1 request block. The full source file is much larger than this chunk, so this report only describes address blocks and register macros visible in lines 1-2678.

The file is a C preprocessor data header, not executable driver logic. Its exported surface is a large set of `#define` constants used by AMDGPU display, DMUB, interrupt, GPIO, clock, resource, and GMC code to build register access tables for DCN 2.0 hardware.

## APIs And Data Surface

The only API surface in this chunk is macro definitions:

- Header guard `_dcn_2_0_0_OFFSET_HEADER`.
- Register offset macros named mostly `mm<REGISTER_NAME>`, for example `mmVGA_MEM_WRITE_PAGE_ADDR`, `mmDCCG_GTC_CNTL`, `mmHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`, and `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB`.
- Matching base-index macros named `<register_macro>_BASE_IDX`, with values such as `0`, `1`, or `2`. These select the register aperture/base index used by the generated AMD register access helpers.
- Address-block comments of the form `// addressBlock: ...` and `// base address: ...`, which group the generated macros by hardware block.

Within lines 1-2678 there are 2,380 `#define` directives: 1,191 register-offset macros and 1,189 `_BASE_IDX` companion macros. The count is odd because the chunk ends immediately after `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB` and before its `_BASE_IDX` line.

No functions, structs, enums, typedefs, variables, inline helpers, or include directives are defined in this chunk.

## Address Blocks Covered

Visible address blocks include:

- VGA and legacy display decode: `dce_dc_mmhubbub_vga_dispdec` defines VGA memory, render, sequencer, mode, surface, DAC, CRTC, graphics, attribute, and source-select offsets.
- Display clock generator and clocking: `dce_dc_dccg_dccg_dispdec`, `dce_dc_dccg_dccg_dfs_dispdec`, `dce_dc_dccg_dccg_pll_dispdec`, and DCCG perfmon blocks define PHY PLL pixel clock resync, DP DTO, DSC clock DTO, reference clock, GTC, DISPCLK/DPPCLK/SYMCLK controls, clock gating, and PLL/DENTIST/FMON offsets.
- DMU/DMCU/IHC: `dce_dc_dmu_rbbmif_dispdec`, `dce_dc_dmu_dc_pg_dispdec`, `dce_dc_dmu_dmu_misc_dispdec`, `dce_dc_dmu_dmcu_dispdec`, `dce_dc_dmu_ihc_dispdec`, and a DMU perfmon block define firmware mailbox, power gating, microcontroller, interrupt, slave/master interface, and related debug/status offsets.
- Writeback and MCIF writeback: `dce_dc_wb0_dispdec_cnv_dispdec`, `dce_dc_wb0_dispdec_wbscl_dispdec`, `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec`, `dce_dc_mmhubbub_mcif_wb0_dispdec`, and `dce_dc_mmhubbub_mcif_wb1_dispdec` define writeback converter, scaler, arbiter, buffer, watermark, VMID, address, and perfmon offsets.
- MMHUBBUB, VGAIF, and HUBBUB: `dce_dc_mmhubbub_mmhubbub_dispdec`, `dce_dc_mmhubbub_vgaif_dispdec`, `dce_dc_dchubbub_hubbub_sdpif_dispdec`, `dce_dc_dchubbub_hubbub_ret_path_dispdec`, `dce_dc_dchubbub_hubbub_dispdec`, `dce_dc_dchubbub_hubbub_vmrq_if_dispdec`, and their perfmon block define hub control, VM fault/status, watermark, SDP, return path, request queue, VM, timeout, and debug offsets.
- Display audio/HDA: `dce_dc_hda_azf0stream0_dispdec` through `stream15`, endpoint blocks, input endpoint blocks, `azf0controller`, `azf0root`, `az_misc`, and HDA perfmon define AZALIA stream, endpoint, controller, root, converter, pin, wall-clock, interrupt, and audio capability/status offsets.
- HUBP0 pipeline: `dce_dc_dcbubp0_dispdec_hubp_dispdec`, `hubpreq`, `hubpret`, `cursor0`, `hubp_dcperfmon`, and `hubpxfc` define surface configuration, viewport, request sizing, VM/page table, flip/in-use tracking, prefetch, cursor, hubp return path, perfmon, and crossbar/XFC offsets for pipe 0.
- HUBP1 pipeline start: `dce_dc_dcbubp1_dispdec_hubp_dispdec` and the first part of `hubpreq` define equivalent pipe-1 surface, viewport, request, flip, TTU, VM, and page-table offsets through line 2678.

The generated block pattern is important: pipe instances repeat the same register families with different offsets and base addresses. For example HUBP0 has base address `0x0`, while HUBP1 blocks visible here use base address `0x370`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time macro substitution:

1. A C source file includes this offset header for DCN 2.0.0.
2. Higher-level register-list macros or register access helpers combine the `mm...` offset and `mm..._BASE_IDX` constants with field-mask/shift headers and MMIO accessors.
3. Driver code emits reads/writes to hardware registers using the selected ASIC's offsets.

Search-visible users of this header include `display/dmub/src/dmub_dcn20.c`, `amdgpu/gmc_v10_0.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, `display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`, and `display/dc/resource/dcn20/dcn20_resource.c`. The actual read/write sequencing, locking, register polling, and hardware state transitions live in those consumers, not in this header.

## State And Invariants

The chunk contributes immutable compile-time state:

- Register offset values are hexadecimal register indices within DCN 2.0.0 display register spaces.
- Each complete register entry is expected to have exactly one `_BASE_IDX` companion. Consumers rely on both pieces when constructing `REG_LIST`, `REG_FIELD`, or MMIO helper tables.
- Base-index values are not field values; they select the address aperture/base group. Visible values are `0` for early MMHUBBUB/VGA memory page registers, `1` for many display decode/register blocks, and `2` for DCN hub/HUBP register blocks.
- Repeated instance blocks are expected to preserve a stable per-pipe naming pattern. HUBP0/HUBPREQ0/HUBPRET0/CURSOR0/HUBPXFC0 definitions are followed by corresponding HUBP1/HUBPREQ1 definitions with shifted offsets.
- Comments encode generated address-block names and base addresses. Although comments are not compiled, they are useful for validating that macro names and offsets remain aligned with the hardware register database.
- Some register names intentionally alias the same offset, especially legacy VGA indexed/data aliases such as `mmCRTC8_IDX`/`mmCRTC8_DATA` and DAC/attribute/general-register names. These aliases should not be deduplicated by hand because consumers may reference semantic names.

## Dependencies

Direct dependencies are minimal because the header is self-contained preprocessor data. It depends only on the C preprocessor and on include order that avoids conflicting `mm...` macro names from another ASIC header in the same translation unit.

Semantic dependencies include:

- The corresponding DCN 2.0.0 shift/mask headers in the same ASIC-register tree. Offset constants alone identify register addresses, while field headers identify bit positions and masks.
- AMD display register-access helper macros that expect the `mm<REG>` and `mm<REG>_BASE_IDX` naming convention.
- DCN 2.0 consumer modules that include this header for ASIC-specific register lists, notably DMUB, IRQ service, GPIO factory, clock manager, resource construction, and GMC display-related register setup.
- Related generated offset headers for other ASIC versions, such as `dcn_2_0_1_offset.h`, `dcn_2_1_0_offset.h`, and `dcn_3_0_0_offset.h`, which share many macro names but may carry different availability or offsets.

## Risks

- Manual edits are high risk. A wrong offset or `_BASE_IDX` value can compile cleanly but redirect MMIO reads/writes to the wrong hardware register.
- This header defines common `mm...` macro names that also exist in other ASIC-generation headers. Including multiple incompatible offset headers in one translation unit can cause macro redefinition or silent coupling to the wrong ASIC layout if include guards and local register lists are mishandled.
- Chunk-local validation cannot prove complete pair integrity because the requested range cuts the HUBPREQ1 table in the middle of a register pair.
- Alias offsets are intentional in legacy VGA and indexed-register areas. Mechanical duplicate-removal or sorting by value could break semantic register references.
- Pipe-instance blocks are repetitive. Copy/paste or generator errors are hard to spot visually because HUBP0 and HUBP1 names differ by small instance digits while offsets shift by a fixed hardware layout.
- No compile-time type checking protects the macros. Consumers treat these as raw constants, so semantic correctness depends on the generated register database.

## Unresolved Cross-Chunk References

- Line 2678 defines `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB`, but its matching `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB_BASE_IDX` is on the next line outside this chunk.
- The remainder of `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` continues after the requested range and is needed to complete HUBPREQ1 VM/control/prefetch/debug coverage.
- Later chunks should contain the remaining HUBP instances, DPP, MPC, OPP, OPTC, DIO/DCIO, DSC, DMCUB, XFC, indirect VGA/AZ blocks, and the closing `#endif` for `_dcn_2_0_0_OFFSET_HEADER`.
- Field masks/shifts and consumer register-list definitions are outside this chunk, so this chunk alone cannot identify bit-level meaning or runtime sequencing for any register.
