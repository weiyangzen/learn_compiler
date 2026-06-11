# Research: sources/bpftrace/src/output/output.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/output.cpp`
- Purpose: defines comparison operators for composite `Primitive` members and stream insertion for `Primitive`.
- Important symbols: `operator<=>`/`operator==` for `Array`, `Tuple`, `Record`; `operator<<` delegates rendering to `TextOutput`.
- Dependencies: `output/text.h`.
- Integration role: centralizes the default textual representation of primitives so both generic streams and other subsystems share one formatter.
- Risks: `Primitive` stream formatting always depends on `TextOutput`, so textual semantics are coupled to that backend.
- Study notes: buffer comparison is defaulted in the header, but array/tuple/record comparisons are out-of-line here.
