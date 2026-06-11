# Research: sources/bpf-next/arch/arm/kernel/crash_dump.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/crash_dump.c`
Purpose: old-memory page copy helper for crash dump / kdump reads. Important symbols/config: `copy_oldmem_page()` maps a PFN with `ioremap`, copies out via `copy_to_iter`, then unmaps. Dependencies/integration: used by generic crash-dump infrastructure on ARM. Risks/study: maps a whole page per request; partial-copy semantics come from `copy_to_iter()` return value.
