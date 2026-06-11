# Research: sources/bpf-next/tools/perf/util/block-range.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/block-range.c`
- Purpose: maintains a global red-black tree of non-overlapping instruction ranges representing split/merged basic-block fragments and provides coverage lookup helpers.
- Important symbols: `block_range__find()` searches by address; `block_range__create()` inserts/splits/fills holes so a requested `[start, end]` range becomes exactly representable; `block_range__coverage()` normalizes per-range coverage against the symbol’s max coverage.
- Dependencies: uses Linux rbtree, `annotate.h`, and `symbol__annotation(sym)->branch` for coverage normalization.
- Integration role: supports block-level annotation by turning overlapping branch-derived ranges into a canonical disjoint range set.
- Risks: global singleton state (`block_ranges`) has no visible reset/free path here, so ranges accumulate for process lifetime; no locking is present; correctness depends on the split logic preserving ordering and inherited counters.
- Study notes: `block_range__create()` is the key routine; most of the file is careful tree surgery to maintain disjoint segments while preserving existing metadata.
