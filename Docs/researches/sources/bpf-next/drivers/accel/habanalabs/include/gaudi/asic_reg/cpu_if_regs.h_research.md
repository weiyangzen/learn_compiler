# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/cpu_if_regs.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/cpu_if_regs.h`
- Purpose: auto-generated Gaudi CPU interface register offsets.
- Important symbols/configuration: address-override and AXI attribute registers (`mmCPU_IF_ARUSER_OVR`, `AWUSER_OVR`, `AXCACHE_OVR`, `PROT_OVR`, `MAX_OUTSTANDING`), queue setup registers (`PF_PQ_PI`, `PQ_BASE_ADDR_*`, `CQ_BASE_ADDR_*`, `EQ_BASE_ADDR_*`, `QUEUE_INIT`), and many interrupt triplets for TPC/DMA/SRAM/NIC/HBM plus SEI groups.
- Dependencies: intended to pair with MMIO access helpers elsewhere; this file provides offsets only, not field masks.
- Integration role: the register map enables CPU-side submission/completion setup and interrupt management for Gaudi blocks.
- Risks: because only raw offsets are provided, callers must know field encodings from separate mask/spec sources; as an auto-generated file it should be treated as hardware ABI, not manually edited logic.
- Study notes: the repeated `*_STS`, `*_CLR`, `*_MASK` pattern makes interrupt handling straightforward to scan; queue registers are grouped around `0x442200`, while fault/interrupt registers occupy the `0x442300` and `0x442400` ranges.
