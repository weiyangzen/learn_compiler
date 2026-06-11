# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.h

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.h`
- Purpose: shared Qualcomm Arm SMMU definitions for the main Qualcomm impl and optional debug/TBU support.
- Important symbols/config: `struct qcom_smmu`, `enum qcom_smmu_impl_reg_offset`, `struct qcom_smmu_config`, `struct qcom_smmu_match_data`, and the exported debug hooks `qcom_smmu_context_fault()`, `qcom_smmu_tlb_sync_debug()`, `qcom_tbu_probe()`.
- Dependencies: generic Arm SMMU types (`struct arm_smmu_device`, `struct arm_smmu_impl`), OF match types, platform device types.
- Integration role: carries Qualcomm per-instance metadata (`data`, bypass quirk state, stall bitmap) and compile-time debug stubs so the main Qualcomm file can call into debug helpers unconditionally.
- Risks: `stall_enabled` is a `u32` bitmap keyed by context-bank index, so the tracking surface is narrower than the generic core’s maximum context-bank count.
- Study notes: `cfg` in `qcom_smmu_match_data` is optional and only used by debug/TLB-timeout reporting for implementation-defined register offsets.
