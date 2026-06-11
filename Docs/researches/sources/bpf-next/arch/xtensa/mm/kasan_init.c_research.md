# Research: sources/bpf-next/arch/xtensa/mm/kasan_init.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/kasan_init.c`
- Purpose: early and full KASAN shadow population for Xtensa.
- Key symbols/config: `kasan_early_init()` points all shadow PMDs to `kasan_early_shadow_pte/page`; `populate()` allocates real PTE pages and shadow backing pages with memblock; `kasan_init()` replaces VMALLOC-to-KSEG coverage with writable shadow, then write-protects the early shadow page.
- Dependencies/integration: runs around MMU initialization, uses memblock allocators, page-table helpers, and generic KASAN init.
- Risks/study notes: this code must run before normal allocators and before full KASAN is enabled, hence the manual page table population and TLB flushes. The `BUILD_BUG_ON` checks document required shadow-address invariants.
