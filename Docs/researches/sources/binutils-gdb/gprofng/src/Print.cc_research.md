# Research: sources/binutils-gdb/gprofng/src/Print.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/Print.cc`
- Purpose: central output formatter for gprofng reports. It supports plain text, HTML, delimiter-separated output, annotated source/disassembly, gprof-style caller/callee views, call trees, experiment summaries, and specialized heap/I/O/leak reports.
- Important symbols:
  - `er_print_common_display::open`, `print_output`, `get_output`, `header_dump` manage output destinations and common preambles.
  - `pr_load_objects`, `pr_mesgs`, `print_load_object`, `print_header` are shared report helpers.
  - `print_label`, `print_html_*`, `print_delim_*` generate tabular headers/rows in multiple formats.
  - `er_print_histogram` handles list/detail/gprof/annotated histogram-like outputs.
  - `dump_anno_file` and top-level `print_anno_file` generate annotated source/disassembly from `Module`/`DbeView` data.
  - `er_print_ctree`, `er_print_gprof`, `er_print_leaklist`, `er_print_heapactivity`, `er_print_ioactivity`, `er_print_experiment` each implement one report family.
- Dependencies: extensive use of `DbeView`, `DbeSession`, `Experiment`, `MetricList`, `Hist_data`, `Module`, `Function`, `DataObject`, `HeapData`, `FileData`, `CallStack`, `LoadObject`, `Stats_data`, `Ovw_data`, and utility/string helpers.
- Integration role: converts analysis structures into user-visible reports across CLI/export paths.
- Risks:
  - `print_output` shells out to `/usr/bin/lp` via `system`, interpolating printer name/path directly.
  - `get_output` reads `max - 1` bytes and NUL-terminates, which visibly drops one byte from a file-sized report.
  - CSV escaping is effectively absent: `csv_ize_name` just copies the string.
  - HTML generation is handwritten and includes malformed `</td></tt>` ordering for integer cells.
  - Annotated output and several error paths write directly to `stderr`, coupling formatting and diagnostics.
- Study notes:
  - Percentage columns are derived at print time from `Hist_data::get_percentage`.
  - Annotated output uses function-level totals from a separate `get_hist_data` call mainly to compute percentages.
  - Heap/I/O stack reports recover stack PCs by treating object ids as `stackId`s and calling `CallStack::getStackPCs`.
