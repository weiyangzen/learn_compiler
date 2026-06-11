# Research: sources/bpf-next/tools/perf/util/mem2node.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/mem2node.h`
- Purpose: public interface for NUMA-node lookup by physical address.
- Important symbols:
  - `struct mem2node { root, entries, cnt }`
  - `mem2node__init()`, `mem2node__exit()`, `mem2node__node()`
- Dependencies: RB-tree and integer types, plus forward declarations.
- Integration role: lightweight lookup service for consumers of physical-address-resolved samples.
- Risks: `cnt` appears unused in the visible implementation.
- Study notes: ownership is simple: `entries` is a single backing allocation freed by `mem2node__exit()`.
