## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

**Purpose:** Generated AMD DCN 3.1.6 ASIC register-offset header. It maps symbolic register names to numeric register offsets and companion `_BASE_IDX` selector values for display, audio, memory hub, microcontroller, writeback, interrupt, clock, and VM-related hardware blocks.

**Important symbols/configuration:** The file is entirely preprocessor definitions guarded by `_dcn_3_1_6_OFFSET_HEADER`. Visible register families include `AZCONTROLLER*`, `AZSTREAM*`, `DCCG_*`, `DMCU_*`, `DMCUB_*`, `DWB_*`, `MCIF_WB_*`, `MMHUBBUB_*`, `AZALIA_*`, `DCHUBBUB_*`, and `DCN_VM_CONTEXT*`. Each register has a hex offset, usually paired with `*_BASE_IDX`, which appears to select the register address space/base table. Comments group definitions by `addressBlock` and base address.

**Dependencies:** No C types, functions, or includes are visible. Consumers depend on these macros being included alongside matching mask/shift headers and AMDGPU/DC register access helpers elsewhere. The numeric constants are ABI/hardware-interface data: correctness depends on matching the target ASIC generation.

**Integration role:** This header is consumed by AMD display driver code to build per-ASIC register tables and issue MMIO/register accesses through symbolic names. Repeated indexed blocks define regular hardware instances: HDA/Azalia audio streams/endpoints, DCCG clock controls, DMCU/DMCUB firmware/mailbox registers, writeback/color-processing registers, interrupt routing, hubbub arbitration/watermark controls, and DCN VM context page table registers.

**Risks:** Manual edits are high risk because a wrong offset or `_BASE_IDX` can target the wrong hardware register. Several symbols alias the same offset intentionally, such as data/index views or control/status fields sharing an address, so duplicate values are not necessarily bugs. The provided chunk is partial and ends mid-definition at `regDCN_VM_CONTEXT15_P`, so completeness and final include closure cannot be verified from this view.

**Study notes:** Read this as hardware metadata, not executable logic. The most useful structure is the comment-delimited `addressBlock` grouping plus naming convention: `reg<block><instance>_<register>`. For analysis, compare only within visible blocks and treat base index changes as significant, especially where offsets restart at `0x0000` under different base spaces.
