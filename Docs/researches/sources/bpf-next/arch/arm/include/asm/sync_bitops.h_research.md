# Research: sources/bpf-next/arch/arm/include/asm/sync_bitops.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/sync_bitops.h`
Purpose: UP-safe-but-SMP-ordered bit operations for Xen/external concurrency cases. Key symbols/config: `sync_*bit` aliases, ordered test-and-set/clear/change declarations, and `arch_sync_cmpxchg()` wrapping relaxed cmpxchg with full barriers. Dependencies/integration: used where CONFIG_SMP cannot be assumed but ordering against external agents matters. Risks/study notes: distinction between unordered aliases and fully ordered variants is intentional and easy to misuse.
