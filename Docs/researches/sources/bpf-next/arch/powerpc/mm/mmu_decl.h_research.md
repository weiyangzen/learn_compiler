# Research: sources/bpf-next/arch/powerpc/mm/mmu_decl.h

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/mmu_decl.h`
- Purpose: shared declarations/macros for PowerPC MM implementation files.
- Important symbols/config: TLB invalidation helpers for nohash MMUs, early MMU init prototypes, mapping helpers like `mapin_ram()`, memory globals, hotplug mapping hooks, and misc arch-specific declarations.
- Dependencies/integration: central include point tying together 32-bit, Book3E, Book3S, 8xx, and nohash implementations.
- Risks: many declarations are config-conditional aliases/inlines; mismatched build config expectations can silently select stub behavior.
- Study notes: use this as the index of cross-file MM entry points rather than as logic-bearing code.
