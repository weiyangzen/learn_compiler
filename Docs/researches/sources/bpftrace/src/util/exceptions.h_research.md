# Research: sources/bpftrace/src/util/exceptions.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/exceptions.h`
Defines two exception types: `EnospcException` and `FatalUserException`, both thin `std::runtime_error` wrappers. Integration role: escape hatches for fatal/user-facing control flow outside LLVM `Result` plumbing. Risk: mixed exception/`Result` error handling exists in this codebase; call chains need awareness.
