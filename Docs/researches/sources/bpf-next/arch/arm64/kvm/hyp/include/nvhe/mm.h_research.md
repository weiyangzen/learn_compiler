# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/mm.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/mm.h`
- Purpose: nVHE EL2 MMU mapping/fixmap/private-VA management interface.
- Important symbols/config:
  `pkvm_pgtable`, `pkvm_pgd_lock`, `hyp_create_fixmap()`, `hyp_fixmap_map/unmap()`, `hyp_create_idmap()`, `hyp_map_vectors()`, `pkvm_create_mappings*()`, `pkvm_create_stack()`, `pkvm_alloc_private_va_range()`.
- Dependencies/integration:
  supports EL2 page-table construction, temporary mapping windows, vector mapping, and private VA allocation.
- Risks:
  fixmap/fixblock APIs imply temporary shared mappings; misuse would be dangerous in EL2.
- Study notes:
  mostly declarations; implementation details are elsewhere.
