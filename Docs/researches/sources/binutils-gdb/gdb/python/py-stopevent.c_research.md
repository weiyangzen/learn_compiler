# Research: sources/binutils-gdb/gdb/python/py-stopevent.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-stopevent.c`
- Purpose: builds and emits Python stop events, including breakpoint, signal, and fallback generic stop events.
- Important symbols: `create_stop_event_object` attaches `inferior_thread` and `details`; `py_print_bpstat` renders stop reasons into a Python dictionary via `py_ui_out`, including optional `"finish-value"`; `emit_stop_event` chooses breakpoint/signal/generic event type and emits it.
- Dependencies: stop/breakpoint status (`bpstat`), UI-out machinery, thread FSM async-reply info, Python event registry, thread-event helpers.
- Integration role: this is the main translation layer from GDB stop state into Python event objects consumed by `gdb.events.stop`.
- Risks: event selection overwrites `stop_event_obj` if both a breakpoint list and a non-trap signal are present, so the later chosen event type wins; emitted `details` content depends on UI-output formatting code rather than a dedicated schema; no listeners short-circuit all work.
- Study notes: trap and signal-zero are treated as “normal stop reason” cases and delegated to breakpoint/status formatting; breakpoint objects are collected into a Python list only if `py_bp_object` exists.
