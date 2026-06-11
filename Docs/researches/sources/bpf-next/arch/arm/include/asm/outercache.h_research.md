# Research: sources/bpf-next/arch/arm/include/asm/outercache.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/outercache.h`
Purpose: abstract interface to optional outer/L2 cache controller operations. Key symbols/config: `struct outer_cache_fns`, global `outer_cache`, and wrappers like `outer_inv_range`, `outer_clean_range`, `outer_flush_range`, `outer_flush_all`, `outer_disable`, `outer_resume`. Dependencies/integration: used by cache/TLB/power code; backend populates function table for controllers like L2C. Risks/study notes: wrappers silently no-op when unsupported; `outer_flush_all()`/`outer_disable()` comments note strict atomicity/interrupt constraints.
