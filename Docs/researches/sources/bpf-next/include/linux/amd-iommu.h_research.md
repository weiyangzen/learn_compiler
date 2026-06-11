# Research: sources/bpf-next/include/linux/amd-iommu.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/amd-iommu.h`
- Purpose: public kernel interface to AMD IOMMU detection, guest-assist/IRQ-remap hooks, performance-counter accessors, and SEV/SNP-related helpers.
- Important symbols: `amd_iommu_detect()`, AVIC/GA APIs (`amd_iommu_register_ga_log_notifier`, `amd_iommu_update_ga`, guest-mode activate/deactivate), perf-counter helpers (`amd_iommu_pc_*`), `get_amd_iommu()`, `amd_iommu_snp_disable()`, `amd_iommu_sev_tio_supported()`.
- Dependencies/integration: heavily gated by `CONFIG_AMD_IOMMU`, `CONFIG_IRQ_REMAP`, and `CONFIG_KVM_AMD_SEV`; consumers can compile unconditionally because disabled configs get inline stubs.
- Risks/study notes: disabled-config stubs usually return `0`/`false`, which is convenient but can mask missing-feature paths if callers do not distinguish “unsupported” from “successful no-op”.
