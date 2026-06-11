# Research: sources/binutils-gdb/gprofng/src/Dbe.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gprofng/src/Dbe.cc`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/src/Dbe.cc/chunk-65e4391063b1-00001-of-00002_research.md` |
| 2 | 262144-303827 | `Docs/researches/chunks/sources/binutils-gdb/gprofng/src/Dbe.cc/chunk-65e4391063b1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-65e4391063b1-00001-of-00002`

## `sources/binutils-gdb/gprofng/src/Dbe.cc`

Partial-view note: this chunk is a large API/adapter layer between `gprofng` analysis internals and a front-end boundary. It exposes mostly `dbe*` functions that marshal backend objects into `Vector<T>` containers of primitive values, strings, IDs, or opaque pointers.

**Purpose**
- Central façade over `DbeSession`/`DbeView` state: experiment loading, view lifecycle, metric registration, filter editing, object selection, printing, summaries, timeline/raw-event access, and collector/HWC metadata.
- It looks ABI-facing: many functions flatten rich C++ objects into positional arrays (`Vector<void*>`, `Vector<char*>`, `Vector<int>`) suitable for GUI/IPC consumers.
- The file also includes small local OS helpers for file I/O, directory operations, process listing, and experiment preview.

**Important symbols and configuration**
- `col_ctr`: static `Coll_Ctrl*` used by collection-dialog experiment naming; comment already notes potential race.
- `getDbeView(int)`: hard-fails with `abort()` if the view is missing; this pattern is repeated throughout the file.
- `dsp_type_to_string()`: debugging helper mapping `DSP_*` display kinds to names.
- `COMPARE_BIT`, `MTYPE_MASK`, `GROUP_ID_SHIFT`: bit-packing scheme for compare-mode metric requests in V2 APIs.
- `convert_visbits_to_gui_checkbox_bits()`: important compatibility shim between backend metric visibility bits and GUI checkbox semantics, especially for time-valued metrics.
- `dbeGetMetricTreeNode()`: recursively serializes the registered metric tree, including defaults, registration state, aggregation state, units, and GUI-visible defaults.
- `dbeCalcGroupDuration()` / `dbeCalcGroupGCDuration()`: compare-group aggregators used by overview and timeline-style summaries.
- `dbeGetTLData()` and helpers (`getTimelinePackets`, `getIdxByVals`, `isVisibleTLEvent`, etc.): timeline/event-query path; this chunk ends mid-implementation, but visible logic handles packet sorting, visibility filtering, duration semantics, and representative event selection.

**Dependencies visible in this chunk**
- Session/view/model core: `DbeSession`, `DbeView`, `Experiment`, `ExpGroup`, `Settings`, `PreviewExp`.
- Data/model objects: `Histable`, `Hist_data`, `MetricList`, `BaseMetric`, `Function`, `Module`, `LoadObject`, `DataObject`, `IndexObject`, `MemorySpace`, `PathTree`, `CallStack`, `Sample`, `IOActivity`, `HeapData`.
- Raw-event/timeline path: `DataView`, `DataDescriptor`, `PropDescr`, packet `PROP_*` fields, `JThread`.
- Output/printing: `Print.h` classes like `er_print_histogram`, `er_print_experiment`, `er_print_ioactivity`, `er_print_heapactivity`.
- Utility layer: `util.h`, `StringBuilder`, filesystem wrappers like `dbe_read_dir`, `dbe_create_directories`, `dbe_get_processes`.

**Integration role**
- Acts as the glue layer for nearly every analyzer panel: functions/lines/PCs, source/disassembly, callers/callees, data layout, memory/index objects, I/O, heap, overview/statistics, and timeline.
- Encodes front-end contracts by position rather than named structs; consumers must know exact column order and element meaning.
- Bridges object identity in two ways:
  - legacy opaque `Obj` pointer passing
  - newer ID-based APIs (`uint64_t id`, `dbeGet*V2`), which are safer for cross-boundary transport.

**Risks and notable issues visible here**
- Reliability risk: many entry points call `abort()` on bad view/type/input instead of returning errors, so malformed front-end calls can terminate the process.
- Ownership is manual and inconsistent: pervasive `new`, `delete`, `dbe_strdup`, `free`, and comments like “missing from dbeGetFuncListV2” indicate leak/cleanup fragility.
- The file is a god-object façade: session control, UI marshalling, printing, filesystem access, and timeline logic all live together, making change impact broad.
- API shape is fragile: many return values are positional `Vector<void*>` bundles with magic indexes.
- Visible inconsistency: `dbeGetAnoValue()` produces 9 entries, while `dbeSetAnoValue()` requires `size()==10`; this looks like a caller/ABI mismatch.
- Visible mapping risk: `dbeGetLoadObjectState()` rebuilds `lobjectsNoJava` differently from `dbeGetLoadObjectList()`; the `append(index)` placement looks inconsistent and may desynchronize selection mapping.
- File operations are permissive and non-atomic: `dbeWriteFile()` unlinks then recreates files, caps size at 1 MiB, and assumes text content.
- Potential bounds/contract dependence: several vectors are constructed with small initial sizes and then `store()` is used at higher indexes; correctness depends on custom `Vector` semantics.

**Study notes**
- Read this file by subsystem, not top-to-bottom:
  1. experiment/view/session management
  2. metrics and table serialization
  3. selection/summaries/printing
  4. timeline/raw-event APIs
- The V2 APIs are the cleaner surface to track. They lean on IDs and explicit metric/type strings, while older APIs pass `Obj` pointers and mixed display enums.
- When following behavior, anchor on `DbeView::get_hist_data()` and `DbeView::get_data()`: most list, summary, and print outputs are derived from those calls.
- For compare-mode behavior, track how `mtype` is encoded/decoded with `COMPARE_BIT` and `GROUP_ID_SHIFT`.
- This chunk ends in the middle of `dbeGetTLData()`, so timeline aggregation/output details are incomplete here.

### Chunk 2: `chunk-65e4391063b1-00002-of-00002`

## `sources/binutils-gdb/gprofng/src/Dbe.cc`

This chunk is a mixed “backend utility surface” for gprofng’s database/session layer. The largest visible piece finishes timeline extraction logic, then exposes smaller APIs for event navigation, ad hoc aggregation/plotting, alias lookup, collector control, source-path resolution, archiving, and a simple connection check. Everything is tightly coupled to the global `dbeSession`, `Experiment`, `DataView`, expression parsing/evaluation, and the project’s custom `Vector<>`/`DefaultMap<>` containers.

Important symbols and behavior:
- `dbeGetTLData(...)` tail: converts timeline packets into two outputs, representative events and per-bin chart values. It computes `[lo_pkt_idx, hi_pkt_idx]`, handles duration-aware events, optional reverse scanning, “cumulative charts” for `PROP_HCUR_LEAKS`/`PROP_HCUR_ALLOCS`, and special microstate handling via `PROP_MSTATE`, `PROP_NTICK`, and `ptimerTickDuration`.
- Representative-event logic uses `binRepIdx` plus `reverseScan`/`repsShowDuration` pruning to keep one visible event per bin, favoring longer duration events in reverse order.
- `dbeGetTLDataRepVals(...)` materializes GUI-friendly arrays: start bin, span in bins, packet index, optional stack id (`PROP_FRINFO`), microstate (`PROP_MSTATE`), sample usage (`PROP_SMPLOBJ`), and exact start/end timestamps.
- `dbeGetTLEventCenterTime(...)` and `dbeGetTLEventIdxNearTime(...)` are navigation helpers over visible timeline packets; both depend on visibility-aware lookup helpers rather than raw packet order.
- `Aggr_type`, `getAggrFunc`, `computeAggrVal`: shared aggregation vocabulary for FAIR/MAX/MIN/CNT/SUM/AVG. `computeAggrVal` averages with integer rounding.
- `dbeGetXYPlotData(...)` is the more complete aggregation path in this chunk: parse expressions, filter rows, group by `arg_expr`, aggregate up to three plotted dimensions, then sort keys and emit one vector per function.
- `dbeGetAggregatedValue(...)` appears incomplete or debug-stubbed in the visible code: `assert(prop_ts == -1)`, `assert(key_set != NULL)`, `assert(idx_cur != -1)`, and `assert(id != 0)` contradict surrounding initialization and would abort if executed as shown.
- Source/collector helpers:
  - `dbeGetLineInfo`, `dbeSetAlias`, `dbeGetAlias`
  - `dbeGetSignalValue`, `dbeSendSignal`
  - `dbeGet/Set/UnsetCollectorControlValue`
  - `dbeSetLocation`, `dbeSetLocations`, `dbeResolvedWith_setpath`, `dbeResolvedWith_pathmap`, `dbe_archive`
  - `dbeCheckConnection` is effectively an echo.

Dependencies and integration role:
- Timeline code depends on packet properties (`PROP_TSTAMP`, `PROP_EVT_TIME`, `PROP_MSTATE`, `PROP_FRINFO`, `PROP_SMPLOBJ`, heap props), visibility filters (`isVisibleTLEvent`, `getTLVisibleIdxByVals`, `getTLVisibleIdxByStepping`), and GUI expectations about bin-aligned event rendering.
- Expression-driven APIs depend on `dbeSession->ql_parse(...)` and `Expression::Context`, so they are a bridge between query-language features and chart/report generation.
- Source resolution/archive helpers integrate the analyzer UI with local source lookup and experiment packaging.

Risks and notable issues:
- The visible `dbeGetAggregatedValue(...)` body looks unsafe or unfinished; the asserts imply either missing code in this chunk or a latent crash path.
- Manual memory management is pervasive; ownership is implicit and error-prone, especially with nested `Vector<void*>` and conditionally allocated members.
- Timeline overlap handling is explicitly partial. Comments admit non-deterministic visibility for overlapping duration events, especially under aggregation/zoom/pan combinations.
- Integer truncation/rounding is common in bin mapping and weighted distribution; small timing errors at bin edges are likely.
- `dbeSendSignal` calls `kill()` before rejecting `p == 0` or `p == -1`, so the “not supported” guard is late.
- `dbeGetSignalValue` only recognizes three signals, which is intentionally narrow but easy for callers to misuse.

Study notes:
- Read this chunk as two subsystems: timeline binning/render support first, then generic utility APIs.
- For timeline behavior, track three axes together: packet order is by end timestamp, duration may move effective start backward, and `reverseScan` is used to make representative selection favor wider events.
- The return shapes matter: many APIs return heterogeneous `Vector<void*>` bundles whose slot ordering is an ABI-like contract with GUI/client code.
- If investigating bugs, start with `dbeGetTLData(...)` edge cases around `repsShowDuration`, cumulative charts, and `extendMicrostates`; those branches contain the most policy-heavy logic.
