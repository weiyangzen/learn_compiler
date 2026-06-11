# Research: sources/bpf-next/tools/perf/tests/thread-maps-share.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/thread-maps-share.c`
Validates map sharing among threads in the same process abstraction. It creates a leader plus three sibling threads and another process without an initial leader, checks shared `struct maps` refcounts and equality, removes them from the machine RB tree, and then verifies refcount decrements as threads are released. Dependencies are `machine`, `thread`, and `maps` abstractions. Integration role is ownership/refcount correctness coverage for shared address-space maps. Study note: the test explicitly separates RB-tree residency from refcount lifecycle checks.
