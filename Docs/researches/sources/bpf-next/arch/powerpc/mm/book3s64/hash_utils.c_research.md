# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_utils.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_utils.c`
This is the main 64-bit hash-MMU control plane. It defines global hash/MMU state (`htab_address`, `htab_hash_mask`, `mmu_*_psize`, `mmu_hash_ops`, `hpte_page_sizes`), parses device tree page/segment/HPT sizing, chooses page-size policy, allocates and initializes the HPT, bolts linear mappings, supports debug-pagealloc/KFENCE bolted slot tracking, implements `htab_convert_pte_flags()`, hash fault handling (`hash_page_mm`, `hash_page`, `do_hash_fault`), preload, huge/subpage helpers, batched flush glue, HPT stress mode, memory-hotplug HPT resizing, and address-space randomization policy. Dependencies span firmware mode, SLB code, memblock, per-MM slice state, `mmu_hash_ops`, and many config options; major risks are policy complexity and mode interactions, especially 4K-vs-64K demotion, subpage protection, real-mode constraints during early boot, and correctness of the many fallback paths when hardware/firmware capabilities differ.
