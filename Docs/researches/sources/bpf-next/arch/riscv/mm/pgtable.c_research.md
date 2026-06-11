# Research: sources/bpf-next/arch/riscv/mm/pgtable.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/pgtable.c`
- Purpose and integration: small but central pgtable helpers for access-flag updates, p4d/pud folding behavior, huge-vmap helpers, THP invalidation, and shadow-stack-aware write permission helpers.
- Key symbols/config/deps/risks: `ptep_set_access_flags()` has a special path for `SVVPTC`; `pud_offset()` and `p4d_offset()` depend on runtime page-table-level enablement; huge-vmap helpers convert between leaf and table forms. Study the flush semantics comments, especially THP collapse and non-leaf-to-leaf transitions.
