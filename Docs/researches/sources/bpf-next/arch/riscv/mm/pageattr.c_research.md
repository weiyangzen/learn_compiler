# Research: sources/bpf-next/arch/riscv/mm/pageattr.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/pageattr.c`
- Purpose and integration: kernel page-permission modification helpers behind `set_memory_*`, including huge-mapping splitting for 64-bit linear aliases.
- Key symbols/config/deps/risks: `__set_memory()` walks kernel page tables with `pageattr_ops`, and on 64-bit may split p4d/pud/pmd huge mappings so kernel and linear aliases can be updated consistently. Study the alias update logic: vmalloc/module mappings require per-page linear-alias updates, and flush strategy differs between 32-bit and 64-bit.
