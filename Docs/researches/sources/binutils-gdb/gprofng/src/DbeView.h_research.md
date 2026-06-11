# Research: sources/binutils-gdb/gprofng/src/DbeView.h

Source group: `group-000466-5a4ce8440853`
Grouped report: `Docs/researches/groups/group-000466-5a4ce8440853_research.md`

## `sources/binutils-gdb/gprofng/src/DbeView.h`
- **Purpose:** Declares the `DbeView` API and exposes most view-facing controls for metrics, sorting, filtering, experiment enablement, source/disassembly display options, and event/histogram retrieval.
- **Important symbols/configuration:** Public cache members (`func_data`, `src_data`, `iofile_data`, etc.), selection members (`sel_obj`, `sel_dobj`, `sel_binctx`, `sel_idxobj`), view flags (`ompDisMode`, `filterHideMode`, `showAll`, `showHideChanged`, `newViewMode`), and the `DbeView_status` enum.
- **Dependencies:** Pulls in `DerivedMetrics`, `Hist_data`, `Metric`, `Settings`, `PathTree`, `Table`, and forward declarations for most profiling/data model classes.
- **Integration role:** This header is effectively the contract between the analyzer/UI/reporting code and the profiling back-end view state. Most user-facing toggles are thin wrappers around `Settings`, while heavy operations route into the implementation in `DbeView.cc`.
- **Risks:** The class has a very broad surface area and exposes many mutable members publicly, so invariant enforcement is weak. Ownership is entirely raw-pointer based.
- **Study notes:** The header shows the architectural split clearly: settings wrappers, metric/filter control, histogram/event access, selection handling, and debug dump helpers.
