# Research: sources/bpftrace/src/util/paths.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/paths.h`
Declares the path/binary resolution API surface. This header forms the contract used by probe expansion, process launching, and runtime helpers. Study note: `resolve_binary_path()` returning multiple matches is intentional and consumed by higher-level ambiguity handling.
