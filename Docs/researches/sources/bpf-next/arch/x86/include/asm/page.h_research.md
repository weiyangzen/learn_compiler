# Research: sources/bpf-next/arch/x86/include/asm/page.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/page.h`
- Purpose: top-level x86 page/physical-address header.
- Key symbols/config: includes arch-specific page headers; declares `pfn_mapped[]`; defines `copy_user_page`, `vma_alloc_zeroed_movable_folio`, `__pa`, `__pa_symbol`, `__va`, `virt_to_page`, `virt_addr_valid`, `pfn_to_kaddr`, canonical-address helpers.
- Dependencies/integration: foundational mm header for virtual/physical translation, page copying, memory model glue, and hugepage unmapped-area support.
- Risks: `__pa_symbol` uses relocation-hiding to avoid compiler overflow assumptions; virtual/physical conversion helpers are only valid in kernel-address domains.
- Study notes: read together with `page_32.h` or `page_64.h` for actual platform-specific translation details.
