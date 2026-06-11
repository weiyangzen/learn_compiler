# Research: sources/binutils-gdb/gas/input-scrub.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/input-scrub.c`
Purpose: converts raw/preprocessed input into line-oriented sanitized buffers, manages include/macro expansion stacks, tracks physical/logical file/line positions, and provides context for diagnostics/listing.

Important symbols/configuration: buffer sentinels `BEFORE_STRING`/`AFTER_STRING`, partial-line carry state, `sb`-based macro expansion state, `input_scrub_begin/end/new_file/include_file/include_sb/next_buffer`, line tracking (`physical_input_*`, `logical_input_*`, `is_linefile`), and location helpers `as_where[_physical/_top]`, `new_logical_line_flags`, `as_report_context`.

Dependencies/integration: depends on `as.h`, `filenames.h`, `input-file.h`, `sb.h`, `listing.h`, macro/conditional machinery (`cond_finish_check`, `md_macro_start/end`), and the scrubber started via `do_scrub_begin`.

Risks: many intertwined states (file stack, macro stack, app expansion mode, logical vs physical lines); errors here would misattribute diagnostics or corrupt source buffering. Uses `size_t sb_index = -1` sentinel, which works but is easy to mishandle.

Study notes: key behavior is “whole lines only”: partial trailing lines are retained between fills, and EOF without newline is normalized with an inserted newline plus warning.
