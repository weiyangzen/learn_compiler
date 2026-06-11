# Research: sources/binutils-gdb/gdb/python/py-uiout.h

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/py-uiout.h`
- Purpose: declares `py_ui_out`, a `ui_out` subclass that captures GDB UI output into Python objects instead of streams, initializing itself as a top-level tuple-like container in the constructor.
- Important symbols: `py_ui_out::result()` returns the constructed `gdbpy_ref<>` or restores a deferred Python exception from `m_error`; `object_desc` tracks stack state with `field_name`, `obj`, and `ui_out_type`; `add_field`, `do_begin`, `do_end`, and field emitters are the core object-building hooks.
- Configuration/behavior: forces `do_is_mi_like_p()` to `true`, disables styling via `can_emit_style_escape() == false`, treats tables as lists in `do_table_begin/end`, and no-ops all stream/progress/text/wrapping hooks not needed for structural capture.
- Dependencies: tightly coupled to `python-internal.h` for `gdbpy_ref<>` and Python error transport, and `ui-out.h` for the output protocol and `ui_out_type`.
- Integration role: acts as the bridge for Python-facing APIs that need structured MI-like output serialization without writing to a `ui_file`.
- Risks/study notes: object lifetime and stack discipline matter because `result()` moves `current().obj`; `current_stream()` always returning `nullptr` means this class is unusable for text-stream consumers; actual semantics depend on unseen implementations of `do_begin`, `do_end`, and `add_field`.
