# Research: sources/bpf-next/drivers/md/dm-vdo/thread-registry.h

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/thread-registry.h`
- Purpose: defines the generic thread registry types and API.
- Key symbols/configuration: `struct thread_registry` (`list_head` + `spinlock_t`) and `struct registered_thread` (`links`, `pointer`, `task`).
- Dependencies/integration: low-level utility used by thread-scoped services.
- Risks/study notes: the stored `pointer` is untyped `const void *`, so type discipline is entirely at call sites.
