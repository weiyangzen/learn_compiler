# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash.h`
Purpose: Generic 64-bit hash-MMU glue above page-size-specific formats.

Important symbols/configuration: Includes `hash-4k.h` or `hash-64k.h`; region layout macros (`H_VMALLOC_START`, `H_KERN_IO_START`, `H_VMEMMAP_START`), region IDs, `hash__pte_update`, `hash__ptep_set_access_flags`, `hash__set_pte_at`, hugepage flush hook declarations.

Dependencies: `slice.h`, MMU/page-size definitions, optional THP support.

Integration role: Unifies page-table operations, region decoding, and PTE update/flush behavior for all hash-translation 64-bit builds.

Risks: `hash__pte_update_one` uses `H_PAGE_BUSY` spinning semantics; callers must hold proper locks unless operating on huge mappings. Region ID logic is foundational for VSID/context selection.

Study notes: This is the central “policy” layer above `hash-4k`/`hash-64k`.
