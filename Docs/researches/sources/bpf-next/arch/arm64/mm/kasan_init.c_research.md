# Research: sources/bpf-next/arch/arm64/mm/kasan_init.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/kasan_init.c`
- Purpose: builds early and final KASAN shadow mappings for arm64 generic/SW_TAGS modes, including temporary shadow tables, shadow population for kernel/linear/vmalloc ranges, and TTBR1 switching during remap.
- Important symbols/config: `kasan_early_init()`, `kasan_init_shadow()`, `kasan_map_populate()`, `kasan_populate_early_vm_area_shadow()`, plus the staged allocators `kasan_alloc_zeroed_page()` / `kasan_alloc_raw_page()`. `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_VMALLOC`, page-size, and page-table-depth macros all change layout.
- Dependencies/integration: uses memblock allocators before the normal page allocator, arm64 page-table population primitives (`__pgd_populate`, `__pmd_populate`, etc.), `cpu_replace_ttbr1()`, and KASAN shadow constants/macros from the core KASAN implementation.
- Risks/study notes: the root-level alignment logic is subtle because KASAN shadow may share upper-level tables with the linear region on some VA/page-size combinations. The temporary `tmp_pg_dir` switch is there to keep instrumented code executable while the real shadow is being torn down and rebuilt.
