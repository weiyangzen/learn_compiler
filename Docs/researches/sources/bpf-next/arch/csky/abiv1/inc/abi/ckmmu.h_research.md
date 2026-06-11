# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/ckmmu.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/ckmmu.h`
- Purpose: ABI v1 MMU/TLB register accessors and setup helpers.
- Key symbols: `read_mmu_*`, `write_mmu_*`, `tlb_probe/read/invalid_*`, `setup_pgd()`, `get_pgd()`.
- Dependencies/integration: built on `cprcr/cpwcr` coprocessor register ops; used by MMU context code.
- Risks: raw register programming with little abstraction; `setup_pgd` writes physical pgd address with `BIT(0)` tagging.
- Study notes: compare against v2 to see architectural register naming changes and added barriers.
