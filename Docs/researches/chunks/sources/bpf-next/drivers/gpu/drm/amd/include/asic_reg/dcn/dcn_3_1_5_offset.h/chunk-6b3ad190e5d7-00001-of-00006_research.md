## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

**Purpose:** Auto-generated-style AMD DCN 3.1.5 register offset header for the DRM AMDGPU display stack. This chunk defines preprocessor constants mapping symbolic register names to MMIO register offsets and companion `*_BASE_IDX` values.

**Important symbols/configuration:** The file is guarded by `_dcn_3_1_5_OFFSET_HEADER`. Register names use `reg...` macros, for example `regDENTIST_DISPCLK_CNTL`, `regDMCUB_CNTL`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `regHUBP0_DCSURF_SURFACE_CONFIG`, and `regHUBPREQ1_DCSURF_FLIP_CONTROL2`. Each register usually has a paired `reg..._BASE_IDX` macro. Visible base index values are mainly `2`, with some `0` and `1`, indicating different register base-address spaces used by AMD register access helpers.

**Functional areas visible:** The chunk covers display clock generation/control (`DCCG`, `DP_DTO`, `DPPCLK`, `DSCCLK`, `SYMCLK`), DMCU/DMCUB firmware and mailbox registers, display writeback (`DWB`, `MCIF_WB`), VGA compatibility registers, MMHUBBUB/DCHUBBUB memory and arbitration registers, Azalia HDMI/DP audio registers, VM context/page-table registers, HUBP/HUBPREQ/HUBPRET surface fetch registers, cursor registers, interrupt destinations, power-gating, clock-gating, CRC, performance monitor blocks, and memory power controls.

**Dependencies:** This header has no includes and defines no functions or types. Its consumers must supply the register access machinery that interprets `regX` plus `regX_BASE_IDX`. It likely pairs with separate shift/mask headers for bitfields, but those are not visible in this chunk.

**Integration role:** This is ABI/binary-tooling-relevant hardware mapping data: driver code uses these constants to read/write exact DCN 3.1.5 display hardware registers. The symbolic names decouple higher-level display logic from raw offsets while preserving hardware-specific layout.

**Risks:** Any incorrect offset or base index can cause writes to the wrong MMIO register, leading to display failures, hangs, firmware mailbox breakage, VM faults, or power-management instability. Duplicate offsets are intentional in legacy/indexed register areas, e.g. VGA aliases, so deduplication or “cleanup” would be dangerous. This chunk ends mid-definition after `regHUBPREQ1_DCSURF_FLIP_CONTROL2_BASE_IDX`, so the file is incomplete here.

**Study notes:** Read this as a register map, not algorithmic code. Focus on block comments like `addressBlock:` and `base address:` to understand hardware grouping. Repeated numbered blocks such as `HUBP0`/`HUBP1`, `DC_PERFMON0`...`DC_PERFMON7`, VM contexts `0`...`15`, Azalia streams/endpoints, and watermark sets `A`...`D` show scalable hardware instances.
