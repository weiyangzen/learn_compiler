# Research: sources/bpf-next/drivers/iommu/intel/nested.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/nested.c`
Purpose: Implements Intel nested translation domains where a user-provided stage-1 configuration is nested on an existing stage-2 domain.

Important symbols/configuration: `intel_nested_attach_dev()`, `intel_nested_set_dev_pasid()`, `intel_nested_cache_invalidate_user()`, `intel_iommu_domain_alloc_nested()`, and `intel_nested_domain_ops`. Domain objects store `s2_domain`, `s1_cfg`, device lists, PASID bindings, and link into the parent stage-2 domain via `s2_link`.

Dependencies/integration/risks/study notes: Depends on device-domain metadata, PASID programming (`intel_pasid_setup_nested()`), cache-tag tracking, IOPF plumbing, and parent domain compatibility checks. Error unwinding is careful but multi-step; failures can occur after domain attachment, cache-tag assignment, or IOPF setup. Study this alongside PASID entry encoding in `pasid.c` because nested mode is mostly a PASID-table programming path.
