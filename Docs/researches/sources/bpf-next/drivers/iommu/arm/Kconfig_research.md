# Research: sources/bpf-next/drivers/iommu/arm/Kconfig

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/arm/Kconfig`
Purpose: Kconfig surface for ARM IOMMU drivers, especially ARM SMMU v1/v2 and v3 feature toggles.

Important symbols/configuration:
- `ARM_SMMU` and `ARM_SMMU_V3` are the main driver options.
- v3 feature switches include `ARM_SMMU_V3_SVA`, `ARM_SMMU_V3_IOMMUFD`, `ARM_SMMU_V3_KUNIT_TEST`, `TEGRA241_CMDQV`.
- `ARM_SMMU_V3_IOMMUFD` is gated by `IOMMUFD`.
- `ARM_SMMU_V3_SVA` selects `IOMMU_SVA`, `IOMMU_IOPF`, `MMU_NOTIFIER`.
- Legacy v1/v2 options include bypass defaults and Qualcomm-specific hooks/debug.

Dependencies:
- Architecture guards (`ARM64`, `ARM`, `ARCH_QCOM`, `KUNIT`, `IOMMUFD`) and selected helper subsystems.

Integration role:
- Controls whether the arm-smmu-v3 iommufd, SVA, and KUnit source files are compiled and linked in the ARM IOMMU subtree.

Risks:
- Experimental/help text matters: `ARM_SMMU_V3_IOMMUFD` is explicitly marked experimental.
- Some configs are built-in only or imply subsystem behavior changes such as disabling bypass by default.

Study notes:
- Useful for understanding why `arm-smmu-v3-iommufd.c`, `arm-smmu-v3-sva.c`, and `arm-smmu-v3-test.c` may or may not exist in a build.
