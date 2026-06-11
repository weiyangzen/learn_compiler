# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_counter.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_counter.h`
- Purpose: exported interface for Prestera counter allocation and stats retrieval.
- Important symbols: `struct prestera_counter_stats`, `prestera_counter_get()`, `prestera_counter_put()`, `prestera_counter_stats_get()`, init/fini APIs.
- Dependencies: only kernel types and forward declarations.
- Integration role: narrow API used by ACL action code and switch init/teardown.
- Risks: API contract is implicit here; callers must know that stats reads zero the cached entry and that blocks are reference-counted resources.
- Study notes: pair this header with `prestera_counter.c` to understand lifetime and read semantics before reusing counters in new features.
