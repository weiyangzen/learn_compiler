# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_regs.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_regs.h`
- Purpose: authoritative D71 register map, field macros, block-type enums, limits, and hardware constants.
- Important symbols/configuration: common block offsets (`BLK_*`), functional block registers (`CU_*`, `SC_*`, `BS_*`, `IPS_*`), block-type enum `d71_blk_type`, component limits like `D71_MAX_PIPELINE`, `D71_BLOCK_SIZE`, `D71_DEFAULT_PREPRETCH_LINE`, `struct block_header`.
- Dependencies/integration: foundational header for all D71 code; nearly every MMIO access in the backend uses these definitions.
- Risks/study notes: this is the hardware ABI. Study block-type encoding, input/output ID conventions, and control/status bits first; mistakes here propagate everywhere.
