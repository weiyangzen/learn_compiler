# Research: sources/bpf-next/arch/x86/mm/kmsan_shadow.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/kmsan_shadow.c`
- Purpose: x86-specific KMSAN metadata backing for CPU entry area addresses, which lack normal `struct page` coverage.
- Important symbols/config: defines per-CPU `cpu_entry_area_shadow` and `cpu_entry_area_origin`, both sized to `CPU_ENTRY_AREA_SIZE`.
- Dependencies/integration/risks/study notes: integration is via `arch_kmsan_get_meta_or_null()` elsewhere mapping CEA addresses into these arrays. This file is intentionally minimal; the main study point is why CPU entry area needs a separate shadow/origin backing path.
