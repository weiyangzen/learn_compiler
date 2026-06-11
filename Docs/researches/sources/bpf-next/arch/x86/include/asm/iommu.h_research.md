# Research: sources/bpf-next/arch/x86/include/asm/iommu.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/iommu.h`
Declares global x86 IOMMU policy knobs and provides `arch_rmrr_sanity_check()` for validating reserved-memory regions against e820 types. It bridges ACPI DMAR data with x86 firmware memory maps; the key risk is firmware correctness, which this code explicitly diagnoses as `FW_BUG`.
