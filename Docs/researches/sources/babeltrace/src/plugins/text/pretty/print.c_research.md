# Research: sources/babeltrace/src/plugins/text/pretty/print.c

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/text/pretty/print.c`
- Purpose: core pretty-printer for Babeltrace text output. It formats event headers, timestamps, scope fields, field values, and discarded-items warnings into `pretty->string`, then flushes to `pretty->out`/`stderr`.
- Important symbols/config: `pretty_print_event()`, `pretty_print_discarded_items()`, `pretty_print_init()`, recursive `print_field()`, timestamp helpers (`print_timestamp_wall()`, `print_timestamp_cycles()`), enum/bit-array printers, and global color buffers initialized from `bt_common_color_*()`. Behavior is heavily gated by `pretty->options` flags such as header names, delta, timestamp mode, enum flags, scope names, GMT/date output, and colors.
- Dependencies: Babeltrace field/message/clock APIs, GLib `GString`/arrays, time conversion wrappers, UUID formatting, and `pretty_component` state from `pretty.h` (depth, last timestamps, enum label scratch arrays, MIP version, output stream).
- Integration role: terminal-facing renderer for text plugin output; it is the place where abstract trace model objects become user-visible textual diagnostics and event lines.
- Risks: many branches assume specific field-class invariants; unknown field classes abort. `print_escape_string()` is `O(n^2)` because it calls `strlen()` in the loop. Several error paths only print warnings to `stderr`/`TODO` comments instead of structured logging. Signed enum label lookup stores signed bounds in `uint64_t` locals, which is worth auditing for negative-range correctness.
- Study notes: follow call flow `pretty_print_event()` -> header/scope printers -> `print_field()`. The enum path has two modes: direct mapping labels, then fallback bit-flag decomposition when `print_enum_flags` is enabled.
