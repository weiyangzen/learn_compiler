# Research: sources/bpftrace/src/util/wildcard.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/wildcard.cpp`
Implements wildcard detection, tokenization on `*`, and ordered token matching with optional anchored start/end semantics. Depends on `split_string`. Integration role: probe/path/cgroup wildcard expansion. Risk: matching only understands `*` token sequences; character-class support is only detected by `has_wildcard()`, not implemented here.
