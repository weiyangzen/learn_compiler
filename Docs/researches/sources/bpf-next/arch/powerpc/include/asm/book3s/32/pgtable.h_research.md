# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/32/pgtable.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/pgtable.h`
Purpose: Main 32-bit Book3S page-table format and operations for hash-MMU.

Important symbols/configuration: PTE software/hardware bits (`_PAGE_PRESENT`, `_PAGE_HASHPTE`, `_PAGE_READ`, etc.), swap encoding, `pte_update`, `flush_hash_entry`, accessors/modifiers, page-size layout constants, VMALLOC/IOREMAP address-space definitions.

Dependencies: `pgtable-masks.h`, hash flush/add routines, MMU feature checks, optional 64-bit PTE support on 32-bit platforms.

Integration role: Central implementation contract for mapping, updating, invalidating, and interpreting PTEs in the 32-bit hash page-table tree.

Risks: `pte_update` must synchronize with concurrent hash invalidation; `_PAGE_HASHPTE` preservation rules differ between UP/SMP and 32/64-bit PTEs. Address-space layout macros affect core VM placement.

Study notes: Key conceptual split is Linux page tables vs hardware hash table; many helpers exist just to keep them coherent.
