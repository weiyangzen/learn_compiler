# Research: sources/bpftrace/src/util/int_parser.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/int_parser.cpp`
Implements bpftrace-specific integer parsing with underscore separators, autodetected bases, scientific notation (`1e6`-style), typed suffixes (`u`, `ll`) and time-unit suffixes (`ms`, `s`, `h`), plus rich LLVM errors for overflow and format problems. Depends on `Result` and LLVM error logging. Integration role: parser/typechecker literal ingestion. Risks: scientific notation is deliberately limited to coefficient 1..9 and base-10 exponent semantics; suffix handling is table-driven and strict, so unsupported tails become hard errors.
