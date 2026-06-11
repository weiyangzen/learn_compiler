# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/Makefile

Source group: `group-002047-0cc8e967181b`
Grouped report: `Docs/researches/groups/group-002047-0cc8e967181b_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/Makefile`

- `Purpose:` Build recipe for the older non-v3 `drivers/iommu/arm/arm-smmu` driver family.
- `Important symbols/config:` `CONFIG_ARM_SMMU` builds `arm_smmu.o` from `arm-smmu.o arm-smmu-impl.o arm-smmu-nvidia.o`. Qualcomm-specific pieces are added behind `CONFIG_ARM_SMMU_QCOM` and `CONFIG_ARM_SMMU_QCOM_DEBUG`. `CONFIG_QCOM_IOMMU` separately builds `qcom_iommu.o`.
- `Integration role:` Shows that `arm-smmu-impl.c` and `arm-smmu-nvidia.c` are part of the legacy Arm SMMU driver object, not the v3 driver. This separation matters when comparing vendor-hook structure between generations.
- `Risks:` Kconfig combinations control object composition; missing a config guard here would create link errors or dead code.
- `Study notes:` Use this file to keep the v2/v3 codepaths mentally separate. The preceding `arm-smmu-v3/*` files are not built through this Makefile.
