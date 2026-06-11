# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pt_types.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt_types.h`
- Purpose: page-table core types and PT update operation descriptors.
- Important symbols: `enum xe_cache_level`, `struct xe_pt`, `struct xe_pt_ops`, `struct xe_pt_entry`, `struct xe_vm_pgtable_update`, `struct xe_vm_pgtable_update_op`, `struct xe_vm_pgtable_update_ops`.
- Dependencies/integration: shared contract between PT builder, VM, migrate, and hardware-specific PTE/PDE encoders.
- Risks/study notes: `xe_pt_ops` abstracts hardware encoding; cache-level enum values are driver-level selectors, not hardware bit patterns. Update-op structs embed fixed-size arrays sized to `XE_VM_MAX_LEVEL * 2 + 1`, matching staging logic assumptions in `xe_pt.c`.
