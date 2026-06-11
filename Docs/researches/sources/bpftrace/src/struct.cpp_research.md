# Research: sources/bpftrace/src/struct.cpp

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/struct.cpp`
Purpose: implements record/tuple layout and struct-field management in bpftrace’s type system. Important symbols: `Bitfield` constructor and equality ops, `Struct::CreateRecord/CreateTuple`, `Dump`, field lookup/mutation methods, and `StructManager` add/lookup/probe-arg helpers. Dependencies: `types.h` for `SizedType`, `util/opaque.h`, `util/exceptions.h`, `ast::Probe`, logging, and C++20 ranges. Integration role: this is central to semantic/type handling for tuple/struct values and probe argument structs. Risks/study notes: bitfield math is endian-aware and caps width at 64 bits with a warning; `CreateRecord` reproduces LLVM-like alignment/padding logic, so any divergence affects codegen ABI; `AddField` silently ignores duplicate names, which is deliberate but worth noting.
