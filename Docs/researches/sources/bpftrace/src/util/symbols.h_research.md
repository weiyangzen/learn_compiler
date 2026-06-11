# Research: sources/bpftrace/src/util/symbols.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/symbols.h`
Declares symbol lookup callbacks/structs, ELF symbol table extraction, mangling detection, and string split helpers. It defines the lightweight symbol metadata types used by user-symbol resolution and probe discovery. Study note: ELF symbol maps are sorted with `std::greater<>` specifically so `lower_bound` can resolve containing ranges.
