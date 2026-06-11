# Research: sources/bpf-next/tools/perf/util/thread_map.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/thread_map.h`
Declares the thread-map constructors and small utility operations. Integration role is simple: stable interface over the internal/perf thread-map representation from `<perf/threadmap.h>`. Study note: the actual object layout lives outside this header, so callers should treat maps as opaque refcounted containers.
