# Research: sources/bpf-next/arch/riscv/include/asm/page.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/page.h`
Defines core page and address-translation machinery: hugepage constants, `PAGE_OFFSET` policy, `pgd_t/pte_t/pgprot_t`, kernel mapping metadata, virtual/physical translation macros, and page/virt/pfn helpers. This is one of the most foundational ABI headers; study notes are the split linear-vs-kernel mapping offsets, debug-virtual overrides, and the fact that many later MM/TLB/macros assume these translations are exact.
