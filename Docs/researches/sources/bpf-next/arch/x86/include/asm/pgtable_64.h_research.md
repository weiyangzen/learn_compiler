# Research: sources/bpf-next/arch/x86/include/asm/pgtable_64.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_64.h`
64-bit concrete page-table operations and layout-specific helpers: native set/clear/get-and-clear across all levels, swap entry encoding, boot page-table symbol declarations, `gup_fast_permitted()`, assembler constants/macros, and fixmap/setup helpers. Depends on PTI behavior for folded p4d writes and on `pgtable-invert.h`. Integration role: low-level implementation backend for 64-bit x86 paging. Risk: swap encoding deliberately uses non-present PTE bits around hardware quirks; PTI special-casing in `native_set_p4d()` is easy to miss.
