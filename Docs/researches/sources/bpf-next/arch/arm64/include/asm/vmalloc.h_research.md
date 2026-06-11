# Research: sources/bpf-next/arch/arm64/include/asm/vmalloc.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vmalloc.h`
Purpose: arm64 vmalloc huge-mapping policy hooks.

Important symbols/configuration: when `CONFIG_HAVE_ARCH_HUGE_VMAP` is set, provides `arch_vmap_pud_supported()`, always-true `arch_vmap_pmd_supported()`, PTE contiguous mapping sizing/unmapping helpers, and supported shift selection; always provides `arch_vmap_pgprot_tagged()`.

Dependencies/integration: relies on page table helpers like `pud_sect_supported()`, `pte_valid_cont()`, and tag-aware pgprot handling.

Risks/study notes: contiguous PTE optimization requires both VA and PA alignment; wrong sizing would corrupt mappings or TLB assumptions.
