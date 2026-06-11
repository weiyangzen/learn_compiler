# Research: sources/binutils-gdb/gdb/mi/mi-out.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-out.c`
- Purpose: concrete `ui_out` backend that serializes structured output in MI syntax.
- Important symbols/config: `mi_ui_out::open/close`, `field_separator`, `do_field_string/fmt/signed/unsigned`, `rewind`, `put`, and `mi_out_new` are the core emission path. MI versions map to formatting flags in the constructor.
- Dependencies: built on `ui_out`, `ui_file`, interpreter names (`INTERP_MI*`), and string buffering via `string_file`.
- Integration role: converts higher-level tuple/list/field events into exact MI wire text like `name="value"` and nested `{}` / `[]`, and is used by `mi-main.c` for result records and notifications.
- Risks: many UI hooks are intentionally no-ops (`do_text`, `do_message`, `do_spaces`), so callers relying on richer terminal semantics will see nothing under MI; separator suppression is stateful and correctness depends on balanced `open/close`.
- Study notes: `do_table_*`, `do_begin/end`, and `put/rewind` explain how MI output is buffered before `^done` / `^error` lines are finalized.
