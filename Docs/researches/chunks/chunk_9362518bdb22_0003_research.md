# Chunk Research: chunk_9362518bdb22_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Line range: 13386-13416

## Scope

This chunk is the final slice of the CascadelakeX cache PMU event JSON table. It contains the end of the `SW_PREFETCH_ACCESS.NTA` event object, three complete `SW_PREFETCH_ACCESS.*` event objects, and the closing `]` for the top-level JSON array.

The range is data-only JSON consumed by perf's PMU event generation path. It contains no executable code, functions, classes, or local control structures. The events in this range describe retired software-prefetch instruction counts for x86 CascadelakeX cores.

## APIs And Data Defined

- The visible event namespace is `SW_PREFETCH_ACCESS`, with subevents for specific software prefetch instruction forms.
- Lines 13386-13391 complete `SW_PREFETCH_ACCESS.NTA`, using `Counter` `0,1,2,3`, `EventCode` `0x32`, `SampleAfterValue` `2000003`, and `UMask` `0x1`. The event's opening brace and `BriefDescription` are immediately before this range.
- Lines 13392-13399 define `SW_PREFETCH_ACCESS.PREFETCHW`, counting `PREFETCHW` instructions with `EventCode` `0x32`, `UMask` `0x8`, counters `0,1,2,3`, and default sample period `2000003`.
- Lines 13400-13407 define `SW_PREFETCH_ACCESS.T0`, counting `PREFETCHT0` instructions with `EventCode` `0x32`, `UMask` `0x2`, counters `0,1,2,3`, and default sample period `2000003`.
- Lines 13408-13415 define `SW_PREFETCH_ACCESS.T1_T2`, counting `PREFETCHT1` or `PREFETCHT2` instructions with `EventCode` `0x32`, `UMask` `0x4`, counters `0,1,2,3`, and default sample period `2000003`.
- Line 13416 closes the JSON array for the entire `cache.json` topic file.

These entries expose symbolic perf event aliases. During `jevents.py` processing, `EventName` is lower-cased for the generated perf alias name, `EventCode` becomes the base `event=` selector, `UMask` becomes `umask=`, and `SampleAfterValue` becomes `period=` in generated event strings.

## Control Flow

There is no direct runtime control flow inside this chunk. The relevant generation and runtime flow is external:

1. `tools/perf/pmu-events/jevents.py` loads this JSON file as part of the `arch/x86/cascadelakex` PMU event set.
2. Each JSON object is converted into generated `struct pmu_event` table data in `pmu-events.c`.
3. At perf runtime, CascadelakeX CPU matching selects the generated event table.
4. `pmu_add_cpu_aliases_table()` iterates the table and registers aliases so users can request names such as `sw_prefetch_access.t0` instead of manually specifying `event=0x32,umask=0x2,period=2000003`.

The four visible prefetch subevents are parallel encodings of the same hardware event select `0x32`; control differentiation is entirely through the unit-mask bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The generated data affects perf's alias database for CascadelakeX core PMUs.
- The hardware state observed by these events is the count of executed software prefetch instructions, split by instruction form.
- All visible entries are constrained to programmable core counters `0,1,2,3`.
- The default sampling period is consistently `2000003`, so generated aliases will bias sampling behavior the same way for each visible subevent unless a user overrides the period.
- `SW_PREFETCH_ACCESS.T1_T2` intentionally merges two instruction forms behind one umask value; perf users cannot separate T1 from T2 using this visible alias alone.

## Dependencies

- The file depends on the perf PMU events build path under `sources/linux/tools/perf/pmu-events`, especially `jevents.py`, which parses fields such as `EventName`, `BriefDescription`, `EventCode`, `UMask`, and `SampleAfterValue`.
- Runtime alias creation depends on generated `pmu-events.c` tables and the APIs declared in `sources/linux/tools/perf/pmu-events/pmu-events.h`.
- The aliases are consumed by perf PMU code in `sources/linux/tools/perf/util/pmu.c`, where generated events are added to PMU alias lists.
- CascadelakeX model selection depends on the surrounding x86 PMU events map files and directories outside this chunk.
- Semantic correctness depends on Intel CascadelakeX PMU event definitions for event select `0x32` and the visible umask assignments.

## Risks And Invariants

- The range begins in the middle of the `SW_PREFETCH_ACCESS.NTA` object. A chunk-local parser starting at line 13386 would not see valid standalone JSON.
- The file-level JSON array closes in this range. Removing or misplacing the final `]` would invalidate the complete `cache.json` file.
- All four visible subevents share `EventCode` `0x32`; their identity depends on distinct `UMask` values. Accidentally changing an umask would silently count a different prefetch instruction class while leaving the alias name plausible.
- `SW_PREFETCH_ACCESS.ANY` immediately before this range uses aggregate `UMask` `0xf`; the visible component masks `0x1`, `0x2`, `0x4`, and `0x8` should remain consistent with that aggregate.
- Event names are API-like user-facing aliases after lower-casing. Renaming suffixes such as `.PREFETCHW`, `.T0`, or `.T1_T2` can break scripts and documentation that refer to perf event names.
- The `Counter` field limits these aliases to counters `0,1,2,3`; widening or narrowing that field changes scheduling constraints for perf event groups.

## Unresolved Cross-Chunk References

- Lines 13384-13385 before this range contain the opening brace and `BriefDescription` for the `SW_PREFETCH_ACCESS.NTA` object whose remaining fields start at line 13386.
- The aggregate `SW_PREFETCH_ACCESS.ANY` event immediately before this range is needed to verify the full relationship between `UMask` `0xf` and the per-instruction masks visible here.
- The top-level opening `[` and all earlier cache PMU events are outside this chunk, so full JSON validity and event ordering must be checked at the complete-file level.
- CascadelakeX CPU-to-event-table mapping is external to this chunk, so this range alone cannot prove which CPUID strings expose these aliases.
- The authoritative hardware meaning of event `0x32` and each prefetch umask is external to the JSON file and must be verified against Intel PMU documentation or the source data used to generate this file.
