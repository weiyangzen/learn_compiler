# Research: sources/bpf-next/arch/x86/include/asm/gart.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/gart.h`
Declares AMD64 GART/IOMMU setup state, register bits, and helpers for sizing/enabling aperture translation and validating apertures against e820 RAM. It integrates early IOMMU/GART bring-up with PCI config space; main risks are platform-specific legacy assumptions and aperture validity checks that prevent overlapping real RAM.
