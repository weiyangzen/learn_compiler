# Research: sources/bpf-next/arch/arm/mach-dove/irqs.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/irqs.h`
- Purpose and role: IRQ numbering for Dove bridge, peripherals, GPIO banks, and PMU sub-IRQs.
- Key symbols/config: `IRQ_DOVE_*`, `IRQ_DOVE_GPIO_START`, `IRQ_DOVE_PMU_START`, `DOVE_NR_IRQS`.
- Dependencies, risks, study notes: used throughout common/board/PCIe/IRQ code for resource and dispatch setup.
