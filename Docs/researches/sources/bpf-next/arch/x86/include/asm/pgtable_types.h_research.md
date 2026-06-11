# Research: sources/bpf-next/arch/x86/include/asm/pgtable_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_types.h`
Defines core page-table bit numbers/bitmasks, cache-mode encodings, standard `PAGE_*` protection templates, native make/value helpers for all paging levels, PFN/flag mask helpers, PAT conversions, and lookup/set declarations. Depends on mem encryption, page type geometry, and 32-bit/64-bit specific type headers. Integration role: the foundational type/flag ABI for all x86 paging code. Risks: bit reuse is highly overloaded (`_PAGE_BIT_PSE`, `_PAGE_SWP_SOFT_DIRTY`, `_PAGE_SAVED_DIRTY`, PTI shadow bits); incorrect assumptions about present vs non-present format will corrupt semantics.
