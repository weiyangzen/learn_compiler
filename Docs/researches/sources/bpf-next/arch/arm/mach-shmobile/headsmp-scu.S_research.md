# Research: sources/bpf-next/arch/arm/mach-shmobile/headsmp-scu.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/headsmp-scu.S`
SCU-based secondary CPU entry stub that clears this CPU’s power-status bits in the SCU register block, then falls into `secondary_startup`. Integration depends on being passed the SCU base in `r0`; the critical study point is its direct manipulation of the SCU power status register at offset `#8`.
