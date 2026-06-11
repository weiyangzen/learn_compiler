# Research: sources/bpf-next/arch/riscv/include/asm/pgtable-bits.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/pgtable-bits.h`
Common RISC-V page-table bit assignments. It defines base PTE flags, `_PAGE_SOFT_DIRTY`/`_PAGE_UFFD_WP` behavior gated by `SVRSW60T59B`, `_PAGE_TABLE`, `_PAGE_PROT_NONE`, `_PAGE_PFN_SHIFT`, and `_PAGE_LEAF`. This file is foundational for all PTE encoding/decoding; study note is that some software bits move into high architectural bits only when the extension exists, otherwise they collapse to zero.
