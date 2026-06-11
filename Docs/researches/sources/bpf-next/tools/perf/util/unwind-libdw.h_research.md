# Research: sources/bpf-next/tools/perf/util/unwind-libdw.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/unwind-libdw.h`
Declares libdw-specific unwind state used by the implementation and the invalidation hook used when maps change. Integration role is narrow and build-gated by `HAVE_LIBDW_SUPPORT`. Study note: the flexible-array `entries[]` shows that unwinding collects first, then emits in caller/callee order later.
