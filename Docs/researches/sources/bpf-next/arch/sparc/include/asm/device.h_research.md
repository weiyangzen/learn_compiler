# Research: sources/bpf-next/arch/sparc/include/asm/device.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/device.h`
Purpose: SPARC arch extensions for generic `struct device` / platform-device metadata. Important symbols: `struct dev_archdata`, `struct pdev_archdata`, `of_propagate_archdata()`. Dependencies: OpenPROM limits `PROMREG_MAX`, `PROMINTR_MAX`, OF/platform infrastructure. Integration role: stores IOMMU/STC/host-controller pointers, OF resources, IRQ arrays, NUMA node. Risks/study notes: these structs are key glue between firmware enumeration and driver probe.
