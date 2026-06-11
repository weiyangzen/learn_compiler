# Research: sources/babeltrace/src/param-parse/param-parse.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/param-parse/param-parse.h`
Declares `bt_param_parse(const char *arg, GString *ini_error)`, returning an owned `bt_value *` map or `NULL` on error. The header is intentionally thin and ties the parser to the public value API plus GLib string error reporting. Study note: callers are responsible for owning both the returned value object and the mutable `GString` used as an output buffer.
