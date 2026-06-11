# Research: sources/bpftrace/src/util/cgroup.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/cgroup.h`
Declares cgroup path/root/id helper APIs. Integration role is narrow but important for cgroup-aware builtins and output formatting. Study note: returned path lists are `(hierarchy-name, cgroup-path)` pairs, with v2 `"unified"` prioritized.
