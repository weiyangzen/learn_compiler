# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_component_class.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_component_class.i.hpp`
- Purpose: main SWIG/C++ bridge for Python-defined component classes and message iterators. It maps native `bt_component_class *` to Python classes with `bt_cc_ptr_to_py_cls`, creates native source/filter/sink classes, delegates lifecycle/query/port/message-iterator callbacks into Python, and translates Python exceptions back to Babeltrace status codes.
- Important symbols: `register_cc_ptr_to_py_cls()`, `lookup_cc_ptr_to_py_cls()`, `py_exc_to_status_clear()`, `component_class_init()`, `component_class_query()`, `component_class_message_iterator_init()`, `create_message_iterator_class()`, and the three `bt_bt2_component_class_*_create()` factories. The wrappers use SWIG pointer objects and store live Python objects with `bt_self_component_set_data()` / `bt_self_message_iterator_set_data()`.
- Dependencies/integration: depends on GLib `GHashTable`, Python C API, SWIG types, Babeltrace component/message-iterator APIs, and logging/error helpers from `native_bt_log_and_append_error.hpp`. This is the core integration layer that lets Python user components behave like native plugin components.
- Risks/study notes: ownership is delicate: the hash table does not own keys/values, port user data is manually `Py_DECREF`’d on finalize, and many paths assume `PyErr_Occurred()` invariants are cleared before returning. `bt_bt2_is_python_component_class()` calls `g_hash_table_contains()` without a null-table guard, so callers must ensure registration already happened.
