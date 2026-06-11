# Research: sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_0.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_0.h`
- Purpose: address-bit slicing for MMU v1.0.
- Important symbols: `MMU_V1_0_HOP{0..4}_MASK/SHIFT` plus register offsets `MMU_HOP0_PA43_12`, `MMU_HOP0_PA49_44`, `MMU_ASID_BUSY`.
- Dependencies/integration: layered on top of generic MMU code to decode virtual addresses and program hardware root-table registers.
- Risks/study notes: fixed 5-hop layout is hardware-specific; any consumer must pair masks and shifts exactly.
