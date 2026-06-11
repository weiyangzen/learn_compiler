# Research: sources/bpf-next/arch/loongarch/kernel/mem.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/mem.c`
Purpose: initial memblock population from EFI memory descriptors. Important symbol is `memblock_init()`, which adds/reserves regions by EFI type, computes `max_pfn`/`max_low_pfn`, reserves low 2 MiB and kernel image range, and assigns all memblock regions to NUMA node 0 by default. Dependencies include EFI descriptor iteration and section symbols. Integration role: earliest physical memory inventory before later NUMA/platform refinements. Risks/study notes: ACPI reclaim and unusable memory are both added then reserved, preserving visibility while blocking allocation; node assignment is simplistic here and later NUMA code may refine topology.
