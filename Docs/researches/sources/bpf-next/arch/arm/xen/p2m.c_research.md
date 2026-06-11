# Research: sources/bpf-next/arch/arm/xen/p2m.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/xen/p2m.c`
- Implements ARM Xen PFN<->MFN bookkeeping with an rbtree-backed `phys_to_mach` map, plus foreign grant mapping/unmapping updates.
- Key functions are `__pfn_to_mfn`, `__set_phys_to_machine_multi`, `set_foreign_p2m_mapping`, and `clear_foreign_p2m_mapping`. Integration role is central for foreign-memory and grant mappings; risks are synchronization correctness under `p2m_lock`, overlap handling in the rbtree, and cleanup behavior when partial grant-map setup fails.
