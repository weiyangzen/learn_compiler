# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/slice.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/slice.h`
Purpose: Slice management interface for 64-bit hash-MMU user address-space page-size selection and unmapped-area search.

Important symbols/configuration: Low/high slice geometry (`SLICE_LOW_SHIFT`, `SLICE_HIGH_SHIFT`, counts), `slice_get_unmapped_area`, `get_slice_psize`, `slice_set_range_psize`, `slice_init_new_context_exec`.

Dependencies: Only meaningful with `CONFIG_PPC_64S_HASH_MMU`; optionally advertises hugetlb/unmapped-area arch hooks.

Integration role: Lets the hash MMU choose per-region page sizes and placement, especially for mixed 4K/64K/huge mappings.

Risks: Slice bookkeeping errors would misprogram SLB/page-size assumptions for a process.

Study notes: Interface-only header; actual policy is elsewhere.
