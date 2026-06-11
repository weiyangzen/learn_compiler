# Research: sources/bpf-next/include/linux/soc/dove/pmu.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/dove/pmu.h`
- Purpose: PMU initialization contract for Marvell Dove power domains.
- Important symbols: `struct dove_pmu_domain_initdata`, `struct dove_pmu_initdata`, `dove_init_pmu_legacy()`, and `dove_init_pmu()`.
- Dependencies/integration: initdata carries MMIO bases, IRQ info, and domain descriptors with power/reset/isolation masks.
- Risks/study notes: legacy init exposes raw pointers and masks, so board/platform code must provide consistent register mapping and domain ordering.
