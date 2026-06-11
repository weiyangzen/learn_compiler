# Research: sources/binutils-gdb/gprofng/src/BaseMetricTreeNode.h

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/BaseMetricTreeNode.h`
- Purpose: declares tree nodes used to organize metrics into named/unit-bearing categories.
- Important symbols/config:
  - String macros for unit names and synthetic category node IDs like `L1_DURATION`, `L2_HWC_GENERAL`, `L1_OTHER`, `L1_STATIC`.
  - Node state includes `registered`, `num_registered_descendents`, `isCompositeMetric`, and optional attached `BaseMetric*`.
- Dependencies/integration:
  - Includes `BaseMetric.h`; relies on `Vector<BaseMetricTreeNode*>`.
- Integration role: metadata wrapper for metric browsing and grouping rather than metric computation.
- Risks:
  - Node identity uses raw strings (`name`), so category renames affect lookup behavior.
- Study notes: keep the distinction clear between category-only nodes and nodes backed by a concrete `BaseMetric`.
