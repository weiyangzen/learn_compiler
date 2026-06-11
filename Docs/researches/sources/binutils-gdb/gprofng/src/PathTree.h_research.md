# Research: sources/binutils-gdb/gprofng/src/PathTree.h

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/PathTree.h`
- Purpose: declares the `PathTree` API and most of its storage model. The class is a chunked, sparse metric tree with specialized helpers for callers/callees, self/all views, flame charts, and call-stack extraction.
- Important symbols:
  - `Node` stores `ancestor`, `descendants`, `instr`, and `funclist` linkage.
  - `Slot` stores metric id/type plus chunked per-node value arrays via `mvals`/`mvals64`.
  - `PtreePhaseStatus`, `PtreeComputeOption`, and `PathTreeType` control rebuild and query behavior.
  - Inline helpers `NODE_IDX`, `IS_MVAL_ZERO`, `ASN_METRIC_VAL`, `ADD_METRIC_VAL`, `SUB_METRIC_VAL`, `INCREMENT_METRIC` encode the low-level storage contract.
- Dependencies: depends on `Hist_data`, `Histable`, `Metric`, `Map`, `vec`, `dbe_structs`, and forward declarations supplied by surrounding gprofng headers.
- Integration role: exposes the public metric/query surface used by higher-level views and printers while keeping storage internals private.
- Risks:
  - Raw ownership everywhere; no RAII around `chunks`, `slots`, queues, or internal trees.
  - `NodeIdx` is `long`, so serialized assumptions about size are platform-sensitive.
  - `Slot` uses a union for typed metric storage; callers must respect `vtype` exactly.
  - `MAX_DESC_HTABLE_SZ` is declared but not enforced in the visible code.
- Study notes:
  - Storage is chunked at `CHUNKSZ = 16384`, so node indices are stable and cheap to address.
  - `make_deltas` and `make_ratios` are declared here but not shown in this subset.
