# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgtable.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgtable.h`
Purpose: Main 64-bit Book3S page-table interface, abstracting over hash and radix modes while defining common PTE bits and hugepage/page-table operations.

Important symbols/configuration: Common `_PAGE_*` and `_RPAGE_*` bits, dynamic table geometry variables (`__pte_index_size`, etc.), address-space macros (`VMALLOC_START/END`, `KERN_IO_*`), hugepage helpers, swap encoding, accessors/modifiers for pte/pmd/pud/p4d, dispatchers to `hash__*` vs `radix__*`.

Dependencies: Includes both `hash.h` and `radix.h`, plus barrier/page-table-check infrastructure.

Integration role: Primary MM API surface for 64-bit PowerPC; nearly all higher-level memory-management code on this arch will flow through these helpers/macros.

Risks: Many helpers encode synchronization and transitional invalid states (`_PAGE_INVALID`, serializing PMDs during split). Dual-mode abstraction hides very different semantics underneath; reviewers must keep track of hash vs radix branches.

Study notes: Read common bits first, then focus on dispatch helpers (`pte_update`, `__set_pte_at`, hugepage ops) to see where mode-specific behavior diverges.
