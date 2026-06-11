# Research: sources/bpftrace/src/types_format.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/types_format.h`
Declares formatting entry points for single values and whole maps plus `TypeFormatError`, and exposes `sort_by_key()` mainly for tests. Dependencies are `BPFtrace`, output model types, `SizedType`, `OpaqueValue`, and `Result`. It integrates the type system with output backends. Main study note: the split between `Result<output::Primitive>` and `Result<output::Value>` reflects scalar-vs-aggregate formatting responsibilities.
