# Research: sources/bpf-next/arch/x86/include/asm/pgtable-2level.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable-2level.h`
Implements native two-level (non-PAE 32-bit) page-table operations: set/clear/get-and-clear for PTE/PMD/PUD, swap entry encoding, and no-op/inert PROT_NONE inversion helpers. Integration role: concrete behavior for classic i386 paging under the generic x86 pgtable API. Study note: swap encoding borrows `_PAGE_PSE` as `_PAGE_SWP_EXCLUSIVE`; there is explicitly no inverted-PFN logic on 2-level tables.
