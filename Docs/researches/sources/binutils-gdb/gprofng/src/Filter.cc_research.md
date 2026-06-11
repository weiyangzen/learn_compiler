# Research: sources/binutils-gdb/gprofng/src/Filter.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Filter.cc`
- Purpose: implements numeric selection filters parsed from strings like `1-5,7,9`, used for samples/threads/LWPs/CPUs.
- Core behavior:
  - `update_range()` derives valid ranges from `Experiment` state (`nsamples`, `min_thread`, `max_cpu`, etc.).
  - `set_pattern()` parses `all`, `none`, and comma/range syntax, builds normalized `RangePair` vectors, clips to known bounds, and preserves the old filter on parse failure.
  - `get_advanced_filter()` emits boolean expressions such as `(THRID>=1 && THRID<=4)`, likely for the expression engine.
- Important algorithms: `include_range()` merges overlapping/adjacent intervals in sorted order; `is_selected()` is linear over ranges; `get_next_number()` uses `strtoll`.
- Dependencies: `Experiment`, `StringBuilder`, `util` allocation/string helpers, `Vector`, i18n macros (`GTXT`, `NTXT`).
- Risks: parser only treats `EINVAL` as conversion failure, not overflow; `status` text for selected subsets still prints total/range rather than selection coverage when range is known; manual memory ownership is pervasive.
