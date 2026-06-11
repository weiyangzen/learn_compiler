# Research: sources/bpf-next/tools/perf/util/mem2node.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/mem2node.c`
- Purpose: build and query a physical-address to NUMA-node map from `perf_env` memory-node bitmaps.
- Important symbols/config:
  - Internal `phys_entry { start, end, node }` RB-tree nodes.
  - `mem2node__init()` flattens node bitmaps into sorted physical ranges, merges adjacent blocks on the same node, and inserts them into an RB tree.
  - `mem2node__node()` searches the tree for the node owning a physical address.
- Dependencies: `perf_env` memory topology (`memory_nodes`, `memory_bsize`), Linux bitmap helpers, RB-tree utilities.
- Integration role: lets analysis map sampled physical addresses back to NUMA nodes.
- Risks:
  - Assumes bitmap walk order already yields sorted ranges, which is true for the current representation but implicit.
  - `cnt` exists in the header but is never updated here.
  - Warning path around zero entries suggests environment/kernel feature dependence.
- Study notes: the interesting part is the compaction step before tree insertion; it reduces per-block entries into contiguous node-owned ranges.
