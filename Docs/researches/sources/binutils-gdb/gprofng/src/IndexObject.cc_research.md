# Research: sources/binutils-gdb/gprofng/src/IndexObject.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/IndexObject.cc`
- Purpose: implements `IndexObject`, a `Histable` wrapper for synthetic index dimensions such as thread, CPU, sample, GC event, process, experiment, byte bucket, and duration bucket.
- Important behavior:
  - `set_name_from_context()` can refine thread/process/experiment names using runtime context, Java thread mapping, and comparison-mode metadata.
  - `get_name()` lazily synthesizes human-readable labels for built-in index types, including bucket labels for bytes and durations.
  - custom index objects (`indextype >= INDEX_LAST`) use definitions from `DbeSession` and may format memory-object-specific values specially.
- Important helpers: packed-id extractors (`extractExpgrid`, `extractExpid`, `extractPayload`); `printCompareLabel()` emits baseline/comparison group prefixes.
- Dependencies: `Expression::Context`, `DbeSession`, `DbeView`, `Experiment`, `StringBuilder`, Java thread APIs.
- Integration role: bridges raw numeric/group ids into labels suitable for histograms and filters.
- Risks: packed-id bit layout is hard-coded; name finalization depends on whether Java thread info was available at formatting time.
