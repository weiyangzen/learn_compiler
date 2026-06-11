# Research: sources/bpf-next/drivers/android/binder_alloc.h

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder_alloc.h`
- **Purpose:** Public allocator data model and API for binder buffer management.
- **Important symbols/config:** `struct binder_buffer`, `struct binder_shrinker_mdata`, `struct binder_alloc`, exported allocator/copy APIs, KUnit-only helpers.
- **Dependencies:** Linux MM/list/rbtree/list_lru APIs and UAPI binder definitions.
- **Integration role:** Defines the allocator contract used by binder core, tests, and shrinker logic.
- **Risks:** Several struct fields encode state machines through bitfields (`free`, `allow_user_free`, `async_transaction`, `oneway_spam_suspect`); misuse across call sites can break reclaim or expose unsafe buffer access.
- **Study notes:** Field comments are unusually valuable here; they document invariants better than many call sites.
