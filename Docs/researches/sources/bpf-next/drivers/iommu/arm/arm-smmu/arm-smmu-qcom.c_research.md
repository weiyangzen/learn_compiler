# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.c

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.c`
- Purpose: Qualcomm-specific Arm SMMU implementation layer selecting SoC quirks, Adreno behavior, bypass workarounds, reset hooks, and the optional TBU helper driver.
- Important symbols/config: `qcom_smmu_actlr_client_of_match`, `qcom_smmu_tlb_sync()`, Adreno helpers (`qcom_adreno_smmu_write_sctlr`, `*_set_stall`, `*_set_ttbr0_cfg`, `*_alloc_context_bank`), `qcom_smmu_cfg_probe()` for S2CR/bypass quirks, `qcom_smmu_write_s2cr()`, `qcom_smmu_create()`, SoC match tables and `qcom_smmu_impl_of_match[]`.
- Dependencies: generic Arm SMMU `impl` hook surface, Qualcomm SCM availability, Adreno private interface (`adreno_smmu_priv`), OF/ACPI matching, and `qcom_tbu_probe()` from the debug file.
- Integration role: instantiated by `qcom_smmu_impl_init()` from the generic Arm SMMU probe path; supplies alternative `struct arm_smmu_impl` tables for generic Qualcomm, SMMU-500, and Adreno variants.
- Risks: many behaviors are DT-compatible gated; bypass emulation consumes a context bank and rewrites S2CR meaning; GPU TTBR0/TTBR1 switching is stateful and rejects repeated misuse; `devm_krealloc()` changes the concrete object layout from `arm_smmu_device` to `qcom_smmu`.
- Study notes: the two main themes are ACTLR tuning per client and firmware/hypervisor workarounds, especially the “BYPASS writes become FAULT” quirk handled in `qcom_smmu_cfg_probe()` and `qcom_smmu_write_s2cr()`.
