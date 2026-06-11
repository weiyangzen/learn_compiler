# Research: sources/bpf-next/io_uring/alloc_cache.h

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/alloc_cache.h`
- Purpose: inline API for push/pop allocation caching with KASAN-aware poisoning.
- Important symbols: `IO_ALLOC_CACHE_MAX`, `io_alloc_cache_put/get`, `io_cache_alloc`, `io_cache_free`.
- Dependencies/integration: depends on `struct io_alloc_cache` from `linux/io_uring_types.h` and KASAN mempool helpers.
- Risks/study notes: cached objects may be partially zeroed via `init_clear`; under KASAN, unpoisoning and explicit clearing are required on reuse.
