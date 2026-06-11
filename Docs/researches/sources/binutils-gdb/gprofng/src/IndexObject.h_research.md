# Research: sources/binutils-gdb/gprofng/src/IndexObject.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/IndexObject.h`
- Purpose: declaration for `IndexObject` and index-object-type metadata.
- Important symbols:
  - built-in `IndexObjTypes_t`: threads, CPUs, samples, GC events, seconds, processes, experiments, bytes, duration.
  - packed-id bitfield constants (`INDXOBJ_*_SHIFT/MASK`) for experiment/thread composite ids.
  - `IndexObjType_t`, which stores user-defined/custom index-space metadata and expression objects.
- Dependencies: `Histable`, `Expression`.
- Integration role: used by indexing/grouping features and machine-model-defined index objects.
- Study notes: `requires_string_sort()` flags cases where alpha sort should use generated text instead of numeric index ordering.
