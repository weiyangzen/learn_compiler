# Research: sources/bpf-next/arch/powerpc/mm/init_32.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/init_32.c`
- Purpose: 32-bit MMU bootstrap, lowmem sizing, RAM mapping, early ioremap window setup, KASAN MMU init, and KUP enablement.
- Important symbols/config: `MMU_init()`, globals `total_memory`, `total_lowmem`, `lowmem_end_addr`, `__max_low_memory`, `virt_phys_offset` under `CONFIG_RELOCATABLE`.
- Dependencies/integration: sequences platform hooks `MMU_init_hw()` and `mapin_ram()`, then `kasan_mmu_init()`, `setup_kup()`, and feature fixups. Uses memblock-derived RAM size and optional 85xx lowmem adjustment.
- Risks: current memblock limit is relaxed only after the linear map is in place; incorrect lowmem truncation affects everything from highmem to early allocators.
- Study notes: this is the main “bridge” from very early arch setup to generic MM initialization on 32-bit.
