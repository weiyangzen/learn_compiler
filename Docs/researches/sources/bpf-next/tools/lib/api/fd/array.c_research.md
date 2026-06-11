# Research: sources/bpf-next/tools/lib/api/fd/array.c

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fd/array.c`
- Purpose: dynamic `pollfd` array management helpers with parallel per-entry metadata.
- Important symbols: `fdarray__init/grow/new/exit/delete/add/dup_entry_from/filter/poll/fprintf`.
- Dependencies: `array.h`, libc allocators, `poll(2)`.
- Integration role: reusable infrastructure for tools that monitor many FDs and need lightweight metadata/compaction logic.
- Risks: `fdarray__grow()` frees the newly reallocated `entries` pointer on `priv` realloc failure, leaving original allocation leaked and `fda->entries` dangling conceptually; `filter()` marks dead entries but does not compact, so `nr` remains high.
- Study notes: design favors stable indexes over compaction; `priv` union lets callers attach either index or pointer data.
