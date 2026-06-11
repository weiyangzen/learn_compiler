# Research: sources/bpf-next/arch/s390/boot/vmem.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/vmem.c`
- Purpose: constructs early kernel page tables and address-space control structures, including identity map, kernel map, lowcore mappings, and optional KASAN shadow population.
- Important symbols: preserved `s390_invalid_asce`, optional `direct_pages_count`; `enum populate_mode` drives physical-address resolution and mapping style; allocators `boot_crst_alloc()`/`boot_pte_alloc()` source from `RR_VMEM`; large-page opportunism via `try_get_large_pud_pa()` / `try_get_large_pmd_pa()`; `setup_vmem()` builds CRST hierarchy, maps lowcore first, then identity/kernal/amode31/abs-lowcore, loads ASCEs into control registers.
- Dependencies/integration: uses layout decisions from `startup.c`, physical allocations from `physmem_info.c`, s390 MMU helpers/macros, KASAN boot metadata embedded in `vmlinux_info`, and machine lowcore state.
- Risks/study notes: mapping order matters to avoid accidentally covering lowcore with a large identity page. `init_mm.pgd` is temporarily rewritten from virtual to physical address before DAT is on. KASAN zero-shadow shortcuts install shared shadow tables for large aligned spans.
