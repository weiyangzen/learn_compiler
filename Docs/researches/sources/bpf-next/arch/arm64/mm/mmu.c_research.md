# Research: sources/bpf-next/arch/arm64/mm/mmu.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/mmu.c`
- Purpose: core arm64 kernel page-table construction and mutation machinery: early linear-map creation, idmap/KPTI support, live mapping updates, splitting large mappings, vmemmap/hotplug teardown, and TTBR1 replacement.
- Important symbols/config: `__create_pgd_mapping*()`, `pgattr_change_is_safe()`, `map_mem()`, `split_kernel_leaf_mapping()`, `linear_map_maybe_split_to_ptes()`, `create_idmap()`, `mark_rodata_ro()`, `pud_set_huge()/pmd_set_huge()`, `arch_add_memory()/arch_remove_memory()`, and `__cpu_replace_ttbr1()`. Many branches depend on `CONFIG_UNMAP_KERNEL_AT_EL0`, `CONFIG_KFENCE`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_RANDOMIZE_BASE`, and BBM/BBML2 CPU capabilities.
- Dependencies/integration: central hub for arm64 MM, using memblock, fixmap-based table editing, TLB maintenance, page-table allocators/constructors, stop-machine coordination, and assembly helpers in `proc.S`. `pageattr.c`, KASAN, KPTI, hotplug, ptdump, and kexec/hibernate all rely on its mapping and split semantics.
- Risks/study notes: the live-mapping split paths are the highest-risk area: they must honor break-before-make rules, avoid conflicting TLB entries, and sometimes stop secondary CPUs in the idmap. Study `force_pte_mapping()`, `linear_map_requires_bbml2`, and the hotplug notifier that blocks removals which would split leaf mappings.
