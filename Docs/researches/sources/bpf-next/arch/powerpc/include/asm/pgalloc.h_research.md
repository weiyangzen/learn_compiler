# Research: sources/bpf-next/arch/powerpc/include/asm/pgalloc.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pgalloc.h`
- Purpose: top-level PowerPC page-table allocation API and cache definitions.
- Important symbols/config: `pgtable_gfp_flags`, `PGALLOC_GFP`, PTE fragment alloc/free APIs, page-table slab cache array `pgtable_cache[]`, and inclusion of Book3S or non-hash allocator backends.
- Dependencies/integration: used by generic MM page-table allocation paths; bridges init/accounting semantics with arch-specific fragment allocation.
- Risks/study notes: `__GFP_ACCOUNT` is suppressed only for `init_mm` in non-module builds; fragment allocation means “pte page” is not always a standalone page allocation.
