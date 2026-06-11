# Research: sources/bpf-next/tools/perf/util/threads.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/threads.c`
Implements the machine-local thread table: a sharded hashmap by TID with per-shard rwsem and a tiny “last match” cache. Core operations are `threads__init/exit`, `threads__find`, `threads__findnew`, `threads__remove(_all_threads)`, and iteration. Dependencies are `hashmap`, `thread` refcounting, and the `THREADS__TABLE_SIZE` sharding policy; integration role is fast thread lookup/creation during event processing. Risk areas are concurrency and cache ownership, but the code carefully retains refs for both map entries and `last_match`.
