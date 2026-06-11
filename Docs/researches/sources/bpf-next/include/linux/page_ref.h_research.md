# Research: sources/bpf-next/include/linux/page_ref.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_ref.h`
- Reference-count API for `struct page` / `struct folio`, with optional debug tracepoints.
- Important symbols/config: ref getters/setters/add/sub/inc/dec, freeze/unfreeze primitives, `folio_try_get()`, and tracepoint-decorated debug hooks enabled by `CONFIG_DEBUG_PAGE_REF`.
- Dependencies/integration: depends on MM types, atomics, page/folio conversion from `page-flags.h`, and tracepoint infrastructure. It is one of the core MM hot-path headers.
- Risks/study notes: freeze/unfreeze are special synchronization primitives for migration/splitting; callers must obey exact expected counts. Debug instrumentation is entirely wrapper-based, so normal semantics remain in the atomic ops regardless of tracing state.
