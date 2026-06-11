# Research: sources/bpf-next/arch/powerpc/mm/init_64.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/init_64.c`
- Purpose: 64-bit MM early policy, especially vmemmap population/freeing and Book3S64 MMU-mode selection/device-tree probing.
- Important symbols/config: vmemmap helpers `vmemmap_populate()`, `vmemmap_free()`, linked-list backing tracking, radix gating via `disable_radix`, `early_check_vec5()`, `mmu_early_init_devtree()`, `memory_block_size`.
- Dependencies/integration: ties together memblock, sparsemem/vmemmap, radix/hash early-init entry points, OF feature negotiation, and hugepage default-size setup.
- Risks: vmemmap reuse/free bookkeeping (`vmemmap_list`, `next`, `num_left`, `num_freed`) is custom and fragile. Early radix eligibility depends on firmware DT properties and command line.
- Study notes: conceptually two subsystems share the file: generic 64-bit vmemmap management, and Book3S64 translation-mode negotiation.
