# Research: sources/binutils-gdb/gdb/dictionary.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/dictionary.h`
Purpose: public API for multi-language symbol dictionaries and iterators. It exposes factory functions for hashed/linear and expandable/non-expandable variants, mutation helpers for expandable dictionaries, iteration/match iteration APIs, size queries, and a small C++ iterator wrapper. Dependencies are `symfile.h`, symbol/language forward declarations, and the opaque internal `dictionary`/`multidictionary` types. Integration role: consumers can build symbol lookup tables without knowing implementation details. Risk/study note: iterator structs are intentionally “opaque but stack-allocatable”; callers must obey sequencing rules around `*_first`/`*_next` and match iterators with consistent lookup names.
