# Research: sources/binutils-gdb/gprofng/src/Print.h

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/Print.h`
- Purpose: declares the reporting/output classes and free formatting helpers implemented in `Print.cc`.
- Important symbols:
  - `Print_params`, `Print_destination`, `Print_mode`.
  - Base class `er_print_common_display`.
  - Derived printers: `er_print_histogram`, `er_print_ctree`, `er_print_gprof`, `er_print_leaklist`, `er_print_heapactivity`, `er_print_ioactivity`, `er_print_experiment`.
  - Free helpers for headers, annotations, HTML, delimiter-separated output, and name escaping.
- Dependencies: `Metric`, `Hist_data`, `Ovw_data`, `Stats_data`, `Emsg`, `Exp_Layout`, `FileData`, `HeapData`, container helpers, and forward declarations for `DbeView`, `Experiment`, `Function`, `LoadObject`.
- Integration role: public interface for the printing subsystem used by the rest of gprofng.
- Risks:
  - Most APIs expose raw pointers and ownership transfer is implicit.
  - Formatting helpers are global functions rather than encapsulated strategies, so behavior is broadly shared and hard to isolate.
- Study notes:
  - `const char nl[]` and `tab[]` are shared formatting literals.
  - `Print_mode` here is about report style, while `Settings` also references a separate `PrintMode` enum for output encoding.
