# Research: sources/bpf-next/arch/arm/mach-dove/dove.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/dove.h`
- Purpose and role: Dove address map and MMIO base definitions.
- Key symbols/config: phys/virt bases for SB/NB registers, PCIe windows, USB, XOR, GE, SATA, UART/I2C/SPI, PMU, RTC, GPIO/MPP, memory controller, etc.
- Dependencies, risks, study notes: foundational header across the Dove subset. Many macros mix physical and already-mapped virtual bases; callers must use the right form.
