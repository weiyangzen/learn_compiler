# Research: sources/bpf-next/arch/arm64/mm/pgd.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/pgd.c`
- Purpose: PGD allocation/free policy, choosing between page allocator and slab cache depending on whether the top-level table consumes exactly one page at runtime.
- Important symbols/config: `pgdir_is_page_size()`, `pgd_alloc()`, `pgd_free()`, and `pgtable_cache_init()`. Behavior changes with dynamic L4/L5 enablement and `CONFIG_ARM64_PA_BITS_52`.
- Dependencies/integration: supports generic MM `mm_struct` creation and relies on low-level `__pgd_alloc/__pgd_free` plus a `kmem_cache` for larger top-level table objects.
- Risks/study notes: runtime folding means the allocation strategy is not purely compile-time. The `PGD_SIZE` alignment requirement for 52-bit PA is architecture-sensitive and enforced with `BUILD_BUG_ON`.
