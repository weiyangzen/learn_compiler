# Research: sources/bpf-next/drivers/iommu/intel/svm.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/svm.c`
Purpose: Intel Shared Virtual Memory domain support for binding process page tables to devices via PASID.

Important symbols/configuration: Capability probe `intel_svm_check()`, MMU notifier callbacks `intel_arch_invalidate_secondary_tlbs()` and `intel_mm_release()`, SVA PASID attach path `intel_svm_set_dev_pasid()`, domain allocator `intel_svm_domain_alloc()`, and `intel_svm_domain_ops`.

Dependencies/integration/risks/study notes: Depends on PASID/ATS/PRI enablement, first-level page-table PASID setup, cache-tag invalidation, and the generic SVA framework. MM teardown is conservative: it clears PASID entries with `fault_ignore=true` before notifier free. Main risks are teardown ordering versus device DMA/page requests and feature mismatches like 1G pages or LA57 support.
