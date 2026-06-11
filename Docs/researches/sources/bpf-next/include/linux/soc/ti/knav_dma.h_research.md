# Research: sources/bpf-next/include/linux/soc/ti/knav_dma.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/knav_dma.h`
- Purpose: public definitions for TI Keystone Navigator PKTDMA descriptors and channel configuration.
- Important symbols: descriptor bit macros, Tx/Rx config enums and structs, `struct knav_dma_cfg`, cacheline-aligned `struct knav_dma_desc`, and open/close/get-flow/ready APIs behind `CONFIG_KEYSTONE_NAVIGATOR_DMA`.
- Dependencies/integration: clients configure DMA channels in terms of hardware descriptor semantics, free-descriptor queues, thresholds, and direction.
- Risks/study notes: descriptor layout is hardware ABI and contains mixed endian-qualified and native fields (`sw_data[]`), so software/private usage must stay out of hardware-touched regions.
