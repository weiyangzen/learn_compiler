# Research: sources/bpftrace/src/util/symbols.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/symbols.cpp`
Implements ELF symbol-table extraction via BCC, symbol/module string splitting for kernel symbol formats, addrrange parsing for kprobe blacklist-style lines, and a quick C++ mangling-prefix test. Integration role: supports symbol resolution, probe expansion, and blacklist/module parsing. Risk: text split helpers assume specific kernel/BCC string formats with assertions on malformed module suffixes.
