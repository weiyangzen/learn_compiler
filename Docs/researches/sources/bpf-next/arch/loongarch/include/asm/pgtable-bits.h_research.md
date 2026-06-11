# Research: sources/bpf-next/arch/loongarch/include/asm/pgtable-bits.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/pgtable-bits.h`
- Purpose/keys: defines software and hardware PTE/PMD bit layout for 32/64-bit, cache modes, `_PFN_MASK`, standard page protections, and `pgprot_nx/noncached/writecombine()`.
- Deps/role: consumed by all page-table construction and permission transitions; uses privilege levels from `loongarch.h`.
- Risks/notes: bit reuse differs sharply between 32-bit and 64-bit; some software bits alias hardware bits, so invalid-present/protnone/dirty semantics must remain coordinated with fault handlers.
