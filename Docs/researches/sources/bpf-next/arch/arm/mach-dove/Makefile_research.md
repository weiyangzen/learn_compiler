# Research: sources/bpf-next/arch/arm/mach-dove/Makefile

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/Makefile`
- Purpose and role: build wiring for Dove common, legacy IRQ/MPP, PCIe, and board code.
- Key symbols/config: always `common.o`; conditional `irq.o mpp.o pcie.o cm-a510.o`.
- Dependencies, risks, study notes: `ccflags-y` points at `plat-orion` headers, underscoring dependence on shared Orion platform code.
