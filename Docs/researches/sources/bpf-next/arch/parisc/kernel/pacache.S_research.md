# Research: sources/bpf-next/arch/parisc/kernel/pacache.S

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/pacache.S`
- Purpose: central PA-RISC assembly for local TLB/cache maintenance plus fast page clear/copy helpers. It implements whole-TLB flushes, page/range cache flush/purge helpers, user-alias page operations, and space-register hashing disable logic.
- Important symbols/configuration: `flush_tlb_all_local`, `flush_instruction_cache_local`, `flush_data_cache_local`, `clear_page_asm`, `copy_page_asm`, `copy_user_page_asm`, `clear_user_page_asm`, `flush_*cache*_page*_asm`, `flush_*cache*_range_asm`, `disable_sr_hashing_asm`. Behavior is heavily split by `CONFIG_64BIT`, `CONFIG_PA20`, and `ALTERNATIVE` patch sites such as `ALT_COND_NO_SPLIT_TLB`, `ALT_COND_NO_ICACHE`, `ALT_COND_NO_DCACHE`, `ALT_COND_RUN_ON_QEMU`.
- Dependencies: relies on PA-RISC control-register/PSW macros from `<asm/*>` headers, imported data symbols such as `cache_info`, `dcache_stride`, `icache_stride`, and kernel constants like `PAGE_SIZE`, `TMPALIAS_MAP_START`, `PAGE_SHIFT`, `KERNEL_PSW`, `REAL_MODE_PSW`.
- Integration role: this is the low-level backend for higher-level cache/TLB APIs used by text patching, DMA sync, page management, and alias-safe user page operations. `parisc_ksyms.c` explicitly exports `clear_page_asm` and `copy_page_asm`.
- Risks: real-mode transitions with `rfi` are fragile and erratum-sensitive; many loops assume cache geometry metadata is correct; comments note hard-coded alias assumptions (max 4 MB alias boundary); temporary alias handling depends on miss handlers knowing register conventions (`%r26`, `%r23`); QEMU alternative path intentionally changes semantics to a single `pdtlbe`.
- Study notes: read this as several families of helpers rather than one flow. The `cache_info`-driven loops explain how generic kernel code avoids baking cache/TLB geometry into C. The alias-page helpers are especially important for understanding PA-RISC synonym handling.
