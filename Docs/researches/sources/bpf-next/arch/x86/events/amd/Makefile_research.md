# Research: sources/bpf-next/arch/x86/events/amd/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/events/amd/Makefile`
- Purpose and key symbols: AMD perf-event build composition; always includes `core.o` and `lbr.o` for AMD CPUs, optionally `brs.o`, `power.o`, `ibs.o`, `amd-uncore.o`, and `iommu.o`.
- Dependencies, integration, risks, study notes: maps AMD-specific Kconfig options to implementation files; useful for seeing which features are modularized separately versus folded into `core.o`.
