# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c`
Purpose: ARM SMMUv3 iommufd/vIOMMU support, including hardware info export, nested domain creation from userspace STEs, VM-scoped invalidation forwarding, and virtual event reporting.

Important symbols/configuration:
- `arm_smmu_hw_info()` returns `struct iommu_hw_info_arm_smmuv3` from live ID registers, with vendor impl fallback.
- Nested attach helpers: `arm_smmu_make_nested_cd_table_ste()`, `arm_smmu_make_nested_domain_ste()`, `arm_smmu_attach_dev_nested()`.
- Userspace validation/allocation: `arm_smmu_validate_vste()`, `arm_vsmmu_alloc_domain_nested()`.
- vSID/vdev integration: `arm_smmu_attach_prepare_vmaster()`, `arm_smmu_attach_commit_vmaster()`, `arm_smmu_master_clear_vmaster()`, `arm_vsmmu_vsid_to_sid()`.
- VM invalidation path: `arm_vsmmu_cache_invalidate()` with `arm_vsmmu_convert_user_cmd()` rewriting VMID/SID into physical command queue format.
- vIOMMU init/size: `arm_smmu_get_viommu_size()`, `arm_vsmmu_init()`.
- Event path: `arm_vmaster_report_event()` rewrites physical SID back to vSID before reporting to iommufd.

Dependencies:
- Core arm-smmu-v3 structures and helpers, uAPI `iommufd.h`, command queue encoding macros, iommufd vIOMMU services.

Integration role:
- Exposes ARM-specific iommufd features analogous to AMD’s `iommufd.c`/`nested.c`, but with richer invalidation ABI and VM event forwarding.
- Hooks into a parent S2 domain and lets userspace supply virtual STE policy for nested/bypass/abort behavior.

Risks:
- User invalidation commands are translated in place; opcode filtering is strict and unsupported commands return `-EIO`.
- `arm_smmu_get_viommu_size()` rejects unsupported cache-coherency or FORCE_SYNC cases, so feature availability depends on low-level hardware quirks.
- Nested attach disallows SSID use and enforces same-SMMU parentage.

Study notes:
- Key mental model: userspace controls a virtual STE, but the driver merges it with host-enforced S2 and physical SID/VMID constraints before programming hardware.
