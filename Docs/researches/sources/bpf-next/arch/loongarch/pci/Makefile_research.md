# Research: sources/bpf-next/arch/loongarch/pci/Makefile

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/pci/Makefile`
- Purpose: build rules for LoongArch PCI support.
- Important configuration: always builds `pci.o`; adds `acpi.o` under `CONFIG_ACPI`.
- Integration: separates generic PCI fixups/runtime from ACPI host-bridge enumeration.
- Risks/study notes: minimal but defines the architecture PCI surface.
