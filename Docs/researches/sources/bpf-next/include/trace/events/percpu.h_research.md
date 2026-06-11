# Research: sources/bpf-next/include/trace/events/percpu.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/percpu.h`
Purpose: traces percpu allocation/free failures and chunk lifecycle. Important symbols/configuration: `percpu_alloc_percpu` captures call site, allocation mode (`reserved`, `is_atomic`), requested/aligned size, base address, offset, percpu pointer, bytes allocated, and `gfp_flags` formatted through `show_gfp_flags()`; separate events cover free, allocation failure, chunk create, and chunk destroy. Dependencies: `linux/tracepoint.h` and `trace/events/mmflags.h`. Integration role: allocator-level visibility for debugging percpu memory behavior. Risks/study notes: raw addresses are exposed, and `gfp_flags` string formatting means external tooling may depend on `mmflags` symbol tables.
