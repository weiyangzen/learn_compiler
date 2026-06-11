# Research: sources/bpf-next/arch/microblaze/include/asm/pgtable.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/pgtable.h`
Purpose: main Linux-style page-table and PTE bit definitions for MicroBlaze. Important content includes `VMALLOC_START/END`, MicroBlaze-specific `_PAGE_*` software/hardware bit mapping, page protection constants (`PAGE_*`), PTE accessors/modifiers, atomic `pte_update`, swap encoding with `_PAGE_SWP_EXCLUSIVE`, and declarations for `do_page_fault`, `map_page`, `mmu_init`, and memory setup globals. Risk is high because the header documents subtle overloading of hardware TLB bits into Linux PTE semantics; study the comment block on bit assignments before touching any permission or swap logic.
