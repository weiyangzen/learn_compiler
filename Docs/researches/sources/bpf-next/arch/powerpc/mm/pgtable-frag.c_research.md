# Research: sources/bpf-next/arch/powerpc/mm/pgtable-frag.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/pgtable-frag.c`
Implements PTE-page fragment allocation and freeing. `pte_fragment_alloc()` first tries a cached fragment in `mm->context`, otherwise allocates a fresh pagetable page via `pagetable_alloc()` and seeds fragment refcounts; `pte_frag_destroy()` and `pte_fragment_free()` tear fragments down, using RCU deferral for non-kernel frees when the folio is marked active.

Dependencies are `struct ptdesc`, per-mm `page_table_lock`, fragment geometry constants like `PTE_FRAG_NR`/`PTE_FRAG_SIZE`, and pagetable ctor/dtor helpers. Integration role is memory-efficiency plumbing for page-table allocation on platforms that split a PTE page into fragments. Study notes: fragment ownership is encoded both in refcount and fragment offset, so off-by-one mistakes here would be severe.
