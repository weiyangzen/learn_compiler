# Research: sources/bpf-next/drivers/iommu/amd/pasid.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/pasid.c`
Purpose: AMD SVA/PASID management for binding device PASIDs to process page tables via per-device GCR3 entries and MMU notifiers.

Important symbols/configuration:
- Capability checks: `is_pasid_enabled()` requires PCI PASID enabled, nonzero `max_pasids`, and allocated `gcr3_tbl`; `is_pasid_valid()` requires `0 < pasid < max_pasids`.
- `iommu_sva_set_dev_pasid()` installs `domain->mm->pgd` into the device’s GCR3 table via `amd_iommu_set_gcr3()` and tracks `(dev,pasid)` in `pdom->dev_data_list`.
- `amd_iommu_remove_dev_pasid()` removes a PASID binding.
- MMU notifier ops: `sva_arch_invalidate_secondary_tlbs()` flushes PASID translations on invalidation; `sva_mn_release()` tears down all PASID bindings when the mm exits.
- `amd_iommu_domain_alloc_sva()` creates an `IOMMU_DOMAIN_SVA` domain and registers the notifier.

Dependencies:
- `amd_iommu_set_gcr3()/clear_gcr3()`, MMU notifier API, `struct mm_struct`, domain locking from `amd_iommu`.

Integration role:
- Provides the `amd_iommu_ops.domain_alloc_sva` path and the `blocked_domain_set_dev_pasid()` removal fallback in `iommu.c`.
- Works on top of per-device GCR3 support prepared during normal attach of SVA-capable domains.

Risks:
- Uses `domain->mm->pgd` directly; assumptions about mm lifetime rely on notifier registration.
- PASID 0 is explicitly excluded here because AMD uses it for non-PASID traffic.
- `pdom->dev_data_list` is a separate PASID binding list from `dev_list`; confusing the two would break teardown/flush logic.

Study notes:
- This file is mostly control-plane list/notifier code; actual hardware invalidation is delegated to `amd_iommu_dev_flush_pasid_pages()`.
