# Research: sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_1.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v1_1.h`
- Purpose: MMU v1.1 variant of v1.0 address decomposition and programming registers.
- Important symbols: same hop masks/shifts as v1.0, but register offsets renamed to `MMU_ASID`, `MMU_HOP0_PA43_12`, `MMU_HOP0_PA49_44`, `MMU_BUSY`.
- Dependencies/integration: supports a hardware revision where traversal geometry stayed constant but MMIO programming addresses changed.
- Risks/study notes: superficially similar to v1.0; mixing the wrong register set would misprogram the MMU despite identical address slicing.
