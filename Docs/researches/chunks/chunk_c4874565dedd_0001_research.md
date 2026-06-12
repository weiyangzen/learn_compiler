# Chunk Research: chunk_c4874565dedd_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 1-2688

## Scope

This chunk is the opening portion of AMD DCN 2.1.0 register offset data for the Linux DRM display driver. It contains the license, include guard start, and generated preprocessor constants for MMIO register offsets and their segment selector indices. The range covers early VGA, DCCG, DMU/DMCU/IHC interrupt, writeback, MCIF writeback, MMHUBBUB, HDA/Azalia audio, DCHUBBUB, and HUBP/HUBPREQ/HUBPRET/CURSOR instances 0 and 1 through `mmCURSOR0_1_DMDATA_SW_CNTL`.

This is not executable logic. Its public surface is a large set of `#define` constants used by display resource, IRQ, GPIO, DMUB, hubbub, hubp, DCCG, DMCU, audio, and writeback code to calculate register addresses.

## APIs And Entry Points

- Header guard API: `_dcn_2_1_0_OFFSET_HEADER` starts at the top of this file and is closed in a later chunk.
- Register offset macros use the pattern `mm<REGISTER_NAME>`, for example `mmVGA_MEM_WRITE_PAGE_ADDR`, `mmDCCG_GATE_DISABLE_CNTL`, `mmDMCU_CTRL`, `mmAZALIA_AUDIO_DTO`, `mmDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `mmHUBPREQ1_DCSURF_PRIMARY_SURFACE_ADDRESS`, and `mmCURSOR0_1_CURSOR_CONTROL`.
- Segment selector macros use the paired pattern `mm<REGISTER_NAME>_BASE_IDX`. Consumers combine `BASE(mm..._BASE_IDX) + mm...` to form the final MMIO offset.
- This chunk defines 1,189 value macros and 1,188 `_BASE_IDX` macros. The count is intentionally uneven because line 2688 defines `mmCURSOR0_1_DMDATA_SW_CNTL`, while its paired `_BASE_IDX` is on line 2689 outside this chunk.
- Address block comments group register families by generated hardware block names and base addresses, including `dce_dc_mmhubbub_vga_dispdec`, `dce_dc_dccg_dccg_dispdec`, `dce_dc_dmu_dmcu_dispdec`, `dce_dc_wb0_dispdec_*`, `dce_dc_hda_*`, `dce_dc_dchubbub_*`, and `dce_dc_dcbubp[0..1]_dispdec_*`.

## Register Families Covered

- Lines 26-147: VGA legacy aperture and VGA display decode registers, including page address registers, CRTC/SEQ/DAC/ATTR aliases, render control, mode control, memory base, interrupt/status, pipe VGA controls, and source selection.
- Lines 150-317: DCCG and DCCG DFS offsets for pixel clock resync, DP DTO, reference/disp/soc/sym clock gating, GTC, DSC/DPP clock DTOs, audio DTOs, OTG pixel-rate controls, vsync latch/counter controls, and `DENTIST_DISPCLK_CNTL`.
- Lines 320-550: DC perfmon instances 0, 1, and 2 plus PLL reserved slots, RBBMIF status/timeout registers, display power-gating domain controls, and DMU miscellaneous clock/memory/interrupt controls.
- Lines 568-702: DMCU firmware, RAM, mailbox, event, interrupt, performance-monitor interrupt, DPRX interrupt, and continuation registers.
- Lines 704-826: IHC/GPU timer and display interrupt status/destination registers, including many `DISP_INTERRUPT_STATUS_CONTINUE*` registers and destination routing for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, and OPTC interrupts.
- Lines 828-1062: Writeback converter/scaler/perfmon and MCIF writeback instance 0 offsets, covering CNV mode/viewport/format, WBSCL scaler filters and CRC/debug controls, `DC_PERFMON3`, and `MCIF_WB0` buffer status/address/watermark/security/size registers.
- Lines 1064-1236: MCIF writeback instance 1, MMHUBBUB control/status, VGAIF, and MMHUBBUB perfmon instance 4 offsets.
- Lines 1238-1648: HDA/Azalia stream, endpoint, controller, codec root, additional stream 8-15, and input endpoint offsets. These include stream index/data windows, controller clock/audio DMA/CRC/memory-power controls, codec parameter/control registers, and audio port connectivity registers.
- Lines 1650-2130: DCHUBBUB SDPIF, return path, core hubbub, perfmon instance 6, VMRQ/VM context, default address, and VM fault offsets. This includes framebuffer/AGP/local HBM aperture registers, DCC configuration, watermark controls, arbitration, compressed-buffer, SDP, request limit, VM context 0-15 page table fields, and fault reporting.
- Lines 2132-2688: DCBUBP/HUBP instance 0 and 1 offsets. Instance 0 includes HUBP, HUBPREQ, HUBPRET, cursor, and perfmon 7. Instance 1 includes HUBP, HUBPREQ, HUBPRET, and the start of cursor 0 offsets through `mmCURSOR0_1_DMDATA_SW_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. All behavior occurs during C preprocessing:

1. Consumers include `dcn_2_1_0_offset.h` together with `dcn_2_1_0_sh_mask.h` and `renoir_ip_offset.h`.
2. Consumer macros such as `REG_OFFSET(reg_name)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, `SRII(reg_name, block, id)`, and `REG(reg_name)` paste tokens to refer to `mm...` and `mm..._BASE_IDX`.
3. `BASE()` expands the `_BASE_IDX` segment selector into a Renoir DCN base segment, usually `DMU_BASE__INST0_SEG<idx>`.
4. The final register address is compiled as a constant expression, typically `BASE(mmREGISTER_BASE_IDX) + mmREGISTER`.

Because the data is macro-only, a missing or mismatched offset macro fails at compile time in the consumer that token-pastes the name.

## State And Data Flow

- The main state encoded here is the generated DCN 2.1.0 MMIO map: each `mm...` macro is an offset within a segment, and each `_BASE_IDX` macro selects which segment base to add.
- Base index values visible in this range are primarily `0`, `1`, and `2`.
  - `0` appears on early VGA memory page address registers.
  - `1` appears on VGA/DCCG display decode offsets.
  - `2` dominates DMCU, writeback, MMHUBBUB, audio, DCHUBBUB, and HUBP-family blocks.
- Some generated comments include hardware block base addresses such as `0x0`, `0x30`, `0x100`, `0x370`, `0x8e8`, `0xd48`, `0xde8`, `0x1534`, `0x1a74`, and `0x1de4`. The macro values themselves are normalized offsets used with the segment base index rather than direct standalone physical addresses.
- Register instance families are encoded in macro names rather than arrays. Examples include `DC_PERFMON0` through `DC_PERFMON8` in this chunk, `MCIF_WB0` and `MCIF_WB1`, `AZF0STREAM0` through `AZF0STREAM15`, VM contexts `0` through `15`, and HUBP/HUBPREQ/HUBPRET/CURSOR instances `0` and `1`.
- Bitfield state is not defined here. Field masks and shifts are provided by `dcn_2_1_0_sh_mask.h`; this file only supplies address offsets and segment selectors.

## Dependencies

- Direct sibling dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h` supplies field masks/shifts for the same register names.
- Segment-base dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/renoir_ip_offset.h` supplies `DMU_BASE__INST0_SEG*` definitions consumed by `BASE()` wrappers in DCN 2.1 users.
- Known consumers include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`, which builds `dmub_srv_dcn21_regs` with `REG_OFFSET(reg)`.
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`, which constructs resource register tables with `SR`, `SRI`, `SRII`, `DCCG_SRII`, and related token-pasting macros.
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`, which includes these offsets alongside interrupt source mappings and masks.
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c` and `hw_translate_dcn21.c`, which translate GPIO/HPD/DDC register names into concrete offsets.
- Higher-level register-list macros in DC display headers depend on these exact names, including DCCG, DMCU, DWB/WBSCL/CNV, MCIF writeback, HUBBUB, HUBP, and cursor register-list families.
- This chunk mirrors patterns from adjacent ASIC-generation offset headers such as `dcn_2_0_0_offset.h`, `dcn_2_0_1_offset.h`, and later `dcn_3_*_offset.h`, so naming consistency across generations is part of the effective API.

## Risks And Edge Cases

- This is generated hardware data. Manual edits are risky because the canonical source is likely an ASIC register database; regeneration may overwrite local changes or reveal drift across related offset/sh-mask headers.
- Register address computation depends on the pair `mmREGISTER` and `mmREGISTER_BASE_IDX`. A correct offset with the wrong base index silently points consumers at the wrong MMIO address.
- Token-pasting consumers provide little type safety. Renaming or deleting a macro generally causes compile failures, but swapping values or base indices can compile and produce display, audio, interrupt, or power-management failures at runtime.
- Duplicate numeric offsets are intentional in legacy VGA indexed/data windows and aliases, for example CRTC/data, sequencer/data, DAC/index, and attribute/general registers share offsets. Treating duplicate values as accidental duplicates would be unsafe.
- Generated address-block comments and macro values use different coordinate systems: comments preserve hardware-block base metadata, while macros are offsets plus base-index selectors. Consumers should not add the comment base address again.
- Several functional areas are safety-sensitive for display operation: VM page table/fault registers, surface addresses and metadata addresses, cursor DMA metadata, interrupt status/destination registers, DMCU/DMCUB communication, and memory power controls.
- This chunk ends in the middle of the `dce_dc_dcbubp1_dispdec_cursor0_dispdec` block. Any automated consumer that processes only this chunk sees an incomplete cursor register family.

## Unresolved Cross-Chunk References

- The `_BASE_IDX` pair for line 2688, `mmCURSOR0_1_DMDATA_SW_CNTL_BASE_IDX`, is on line 2689 in the next chunk. Consumers cannot compute `REG(CURSOR0_1_DMDATA_SW_CNTL)` from this chunk alone.
- `mmCURSOR0_1_DMDATA_SW_DATA` and the following `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec` block begin after this range.
- The header guard closing `#endif` is outside this chunk.
- Additional HUBP/HUBPREQ/HUBPRET/CURSOR instances beyond instance 1, their perfmon blocks, and later DCN display blocks continue in later chunks.
- Field meanings for every register named here are unresolved in this file and must be read from `dcn_2_1_0_sh_mask.h` or higher-level block headers.
- Final behavioral interpretation requires consumer chunks that map these macros into register tables and driver operations, especially `dcn21_resource.c`, `dmub_dcn21.c`, GPIO translation/factory code, IRQ service code, and the relevant hubbub/hubp/dccg/dmcu/writeback headers.
