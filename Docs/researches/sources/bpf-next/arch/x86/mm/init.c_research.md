# Research: sources/bpf-next/arch/x86/mm/init.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/init.c`
Purpose: early x86 MM initialization for direct mapping, page-table allocation, PAT cache-mode translation, PCID/page-size feature setup, initmem freeing, `/dev/mem` policy, and execmem layout. Important symbols: cache mode tables/functions (`cachemode2protval`, `pgprot2cachemode`, `update_cache_mode_entry`), early page-table allocators (`alloc_low_pages`, `early_alloc_pgt_buf`), mapping builders (`init_memory_mapping`, `memory_map_top_down`, `memory_map_bottom_up`, `init_mem_mapping`), and utility paths like `devmem_is_allowed()`, `free_init_pages()`, `execmem_arch_setup()`. Dependencies/integration: tied to memblock, E820, CR4 feature enabling, PAT/PTI/KASLR/PCID, `kernel_physical_mapping_init()`, trampoline setup, text poking, swap limits, and per-CPU TLB state. Risks: this file encodes boot-critical ordering and architectural policy; study notes: focus first on page-size-mask probing, split/merge of mapping ranges, top-down vs bottom-up mapping strategy, and how instrumentation/security features feed into page attributes.
