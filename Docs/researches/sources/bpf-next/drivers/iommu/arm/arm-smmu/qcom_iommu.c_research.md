# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/qcom_iommu.c

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/qcom_iommu.c`
- Purpose: older Qualcomm secure-IOMMU driver, separate from the Arm SMMU path, with explicit per-context-bank child devices and secure monitor interactions.
- Important symbols/config: `struct qcom_iommu_dev`, `qcom_iommu_ctx`, `qcom_iommu_domain`, `qcom_flush_ops`, `qcom_iommu_fault()`, `qcom_iommu_init_domain()`, `qcom_iommu_of_xlate()`, secure helpers `qcom_iommu_sec_ptbl_init()` and `qcom_scm_restore_sec_cfg()`, plus `qcom_iommu_ctx_probe()` and `qcom_iommu_device_probe()`.
- Dependencies: Qualcomm SCM secure APIs, reused Arm SMMU register macros, OF child-platform population, runtime PM, and device links.
- Integration role: registers `qcom-iommu` and `qcom-iommu-ctx` platform drivers; device-tree `iommus` args name a context-bank ASID directly, and attachment programs each referenced child context.
- Risks: stage/page-table model is fixed to `ARM_32_LPAE_S1` with 32-bit IOVA and 40-bit output assumptions; secure page-table initialization is guarded by a global static `allocated`; several PM paths use `pm_runtime_get_sync()`/`put_sync()` without explicit error checks.
- Study notes: secured contexts are intentionally not programmed by Linux (`secured_ctx` short-circuits setup), but still carry a `domain` pointer so faults can be routed and identity detach can clear state.
