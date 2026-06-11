# Research: sources/bpf-next/mm/highmem.c

Source group: `group-003998-d2ae324aec4a`
Grouped report: `Docs/researches/groups/group-003998-d2ae324aec4a_research.md`

## `sources/bpf-next/mm/highmem.c`
- Purpose: shared highmem mapping infrastructure, covering legacy global `kmap()`/`kunmap()` style mappings, per-task `kmap_local_*()` mappings, and page-to-virtual reverse lookup support.
- Important symbols: `kmap_high()` / `kunmap_high()` manage PKMAP slots; `__kmap_to_page()` resolves virtual addresses back to pages; `zero_user_segments()` zeros byte ranges across compound pages; `__kmap_local_pfn_prot()`, `__kmap_local_page_prot()`, `kunmap_local_indexed()`, `__kmap_local_sched_out()`, and `__kmap_local_sched_in()` implement task-local fixmap mappings; `page_address()` / `set_page_address()` maintain the hash table for highmem virtual associations when `HASHED_PAGE_VIRTUAL` is enabled.
- Configuration gates: major sections are split by `CONFIG_HIGHMEM`, `CONFIG_KMAP_LOCAL`, `CONFIG_DEBUG_KMAP_LOCAL`, `ARCH_NEEDS_KMAP_HIGH_GET`, and `HASHED_PAGE_VIRTUAL`. Multiple arch hooks can override mapping index/color behavior.
- Dependencies/integration: relies on fixmap slots, PTE manipulation, TLB/cache flush helpers, migration/preemption control, and task-local `kmap_ctrl` bookkeeping. This is foundational MM/arch glue used by code that must temporarily access highmem pages.
- Risks: PKMAP slot lifecycle is subtle (`pkmap_count`: `0` unused, `1` free-but-needs-flush, `>1` in use); `kmap_high()` may sleep; local mappings require strict push/pop discipline and paired `migrate_disable()` / `migrate_enable()`; sched-out/in restores live per-task mappings and must not desynchronize `kmap_ctrl`.
- Study notes: separate the three mechanisms mentally: PKMAP global mappings, `kmap_local` fixmap-based per-task mappings, and hashed reverse lookup for `page_address()`. The comments around context switch handling explain why local mappings can survive preemption but still need explicit save/restore.
