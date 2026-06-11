# Research: sources/bpf-next/tools/perf/util/dsos.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dsos.h`
- Purpose: public declarations for the DSO collection container.
- Key pieces: `struct dsos` holds an rwsem, pointer array, counts, and a `sorted` flag; APIs cover init/exit, add/find/findnew, build-id scanning, iteration, and kernel/module helpers.
- Dependencies/integration: shared by machine- and namespace-level DSO registries.
- Risks/study notes: the header comment says “sorted for O(n) lookup”, but the implementation actually aims for `O(log n)` long-name lookup via `bsearch`; callers still need to consider locking and sort invalidation.
