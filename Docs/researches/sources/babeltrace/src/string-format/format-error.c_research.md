# Research: sources/babeltrace/src/string-format/format-error.c

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/string-format/format-error.c`
- Purpose: formats `bt_error` and `bt_error_cause` objects into colored, folded human-readable strings.
- Important symbols/config: `format_bt_error_cause()` prints actor identity, source file/line, and folded message; `format_bt_error()` walks causes in reverse and prefixes with `ERROR`/`CAUSED BY`.
- Dependencies: Babeltrace error APIs, GLib `GString`, common color/folding helpers, plugin/component-class name formatter.
- Integration role: canonical string rendering path for multi-cause Babeltrace errors, likely reused by CLI and bindings.
- Risks: assumes every error has at least one cause; unknown actor types abort. Folding failure falls back to raw message, so formatting degrades gracefully but inconsistently.
- Study notes: ordering is intentionally reversed so deepest/root cause appears last, matching the “caused by” narrative.
