# Research: sources/bpf-next/tools/perf/util/threads.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/threads.h`
Declares the sharded `threads` container and its API. Important configuration is `THREADS__TABLE_BITS/SIZE`, which fixes shard count at compile time. Study note: behavior depends on external `thread` refcount discipline; this header exposes the container shape because callers may embed it directly.
