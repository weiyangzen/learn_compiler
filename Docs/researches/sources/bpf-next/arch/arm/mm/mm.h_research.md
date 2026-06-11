# Research: sources/bpf-next/arch/arm/mm/mm.h

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/mm.h`
Purpose: local ARM MM header exposing scratch virtual addresses, top-level PTE helpers, mem-type definitions, static-vm metadata, and selected init/MM prototypes. Important symbols/config: scratch addresses `COPYPAGE_MINICACHE`, `COPYPAGE_V6_FROM/TO`, `FLUSH_ALIAS_START`; `set_top_pte()`/`get_top_pte()` using `top_pmd`; `struct mem_type`, `struct static_vm`, and VM flag extensions like `VM_ARM_SECTION_MAPPING` and `VM_ARM_STATIC_MAPPING`. Integration/risk/study notes: this header is the connective tissue used across copy/flush/ioremap/mmu code; the scratch-address comments explain several otherwise-magic constants in neighboring files.
