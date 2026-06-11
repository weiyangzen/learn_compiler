# Research: sources/binutils-gdb/gdb/python/py-mi.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-mi.c`
- Purpose: provides Python access to MI command execution and MI-formatted notifications/results.
- Important symbols: `py_ui_out` methods (`add_field`, `do_begin`, `do_end`, `do_field_*`) build Python dict/list results from MI UI output; `gdbpy_execute_mi_command` runs an MI command using a temporary `py_ui_out` and returns structured Python data; `serialize_mi_result_1`/`serialize_mi_results` convert Python dicts/lists/iterators/scalars back into MI output; `gdbpy_notify_mi` emits async MI notifications to all MI interpreters.
- Dependencies: MI parser/executor/interpreter APIs, `ui_out`, Python string/integer conversion, UI iteration macros, and terminal redirection helpers.
- Integration role: bidirectional bridge between Python and MI: execute MI and get Python objects, or generate MI notifications/results from Python data.
- Risks: MI field-name validation is strict (`[A-Za-z][A-Za-z0-9_-]*`); oversized Python ints fall back to string serialization; recursive serialization accepts sequences/iterators broadly, so surprising Python objects may serialize in unintended ways.
- Study notes: understand the two directions separately: `gdbpy_execute_mi_command` is MI->Python, `serialize_mi_results`/`gdbpy_notify_mi` are Python->MI.
