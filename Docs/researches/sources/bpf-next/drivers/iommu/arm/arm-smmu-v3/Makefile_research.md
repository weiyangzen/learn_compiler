# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/Makefile

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/Makefile`
Purpose: object composition for ARM SMMUv3 core, iommufd, SVA, Tegra CMDQ-V, and KUnit test units.

Important symbols/configuration:
- `arm_smmu_v3-y := arm-smmu-v3.o`.
- Conditionally adds `arm-smmu-v3-iommufd.o`, `arm-smmu-v3-sva.o`, `tegra241-cmdqv.o`.
- `arm-smmu-v3-test.o` is a separate object under `CONFIG_ARM_SMMU_V3_KUNIT_TEST`.

Dependencies:
- Kconfig symbols from `drivers/iommu/arm/Kconfig`.

Integration role:
- Explains which optional source files extend the base `arm_smmu_v3.o` composite object versus becoming separate test modules.

Risks:
- Optional feature code is link-time compositional, so missing config support silently removes interfaces.

Study notes:
- Important when mapping symbols to config flags during code reading.
