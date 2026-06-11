# Research: sources/bpf-next/arch/x86/include/asm/pgtable-3level.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable-3level.h`
Implements PAE three-level operations: ordered 64-bit PTE/PMD updates, atomic `pxx_xchg64`, clear rules, `pmdp_establish()`, and 64-bit swap encoding with inverted offsets plus `pgtable-invert.h`. Depends on `try_cmpxchg64`, PTI hooks, and PAE layout types. Integration role: concrete page-table mutation semantics for 32-bit PAE. Risk: write ordering is deliberate to avoid transient present entries; swap/PFN inversion encoding is more complex than 2-level and easy to break.
