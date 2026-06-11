# Research: sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v2_0.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v2_0.h`
- Purpose: MMU v2.0 address slicing for both 4K and 64K page modes, plus a `DHOP` scheme.
- Important symbols: `HOP{0..5}_MASK/SHIFT_{4K,64K}`, `DHOP{0..4}_MASK/SHIFT`.
- Dependencies/integration: consumed by v2 MMU code that selects hop extraction by page size and perhaps distinct DMA/dedicated-hop traversal.
- Risks/study notes: dual page-size support increases chance of selecting the wrong mask family; `DHOP4` is custom rather than derived from `HOP*_4K`.
