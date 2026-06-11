# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_offset.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_offset.h`
- Purpose: large DPCS 2.0.0 register offset map for DisplayPort/DP Alt Mode control blocks, covering multiple TX instances, their corresponding RDPCS TX PHY/control blocks, common CR address/data windows, and one RX block.
- Important symbols: per-instance `mmDPCSTX[0..5]_DPCSTX_*` control registers; `mmRDPCSTX[0..5]_RDPCSTX_*` control, SRAM, memory power, scratch, PHY control `0..14`, fuse `0..3`, RX load, DMCU DPALT, and DPALT control registers; `mmDPCSSYS_CR[0..5]_DPCSSYS_CR_ADDR/DATA`; RX-side `mmDPCSRX_*` registers. All exposed macros use `_BASE_IDX 2`.
- Dependencies/integration: comments divide the map by `addressBlock` and base address, showing a replicated hardware layout where each lane/port instance occupies a fixed stride. Consuming display code can use these macros for link bring-up, PHY programming, clock control, debug, interrupt handling, memory power management, and sideband CR accesses.
- Risks/study notes: this file is offset-only, so safe use depends on field definitions from elsewhere. The repeating per-instance structure is useful for studying register stride patterns, but it also makes port-indexing bugs likely. Some addresses are intentionally shared across differently named views, such as `mmRDPCSTX0_RDPCS_TX_CR_ADDR` and `mmDPCSSYS_CR0_DPCSSYS_CR_ADDR`, so code must understand when aliases represent the same underlying register window.
