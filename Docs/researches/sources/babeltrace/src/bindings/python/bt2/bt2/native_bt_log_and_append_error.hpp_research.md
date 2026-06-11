# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_log_and_append_error.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_log_and_append_error.hpp`
- Purpose: central Python-exception to Babeltrace-error-chain conversion layer. It formats current Python exceptions, restores embedded native `bt_error` objects from `bt2._Error`, and appends causes to the current thread error.
- Important symbols: `restore_current_thread_error_and_append_exception_chain_recursive()`, `restore_bt_error_and_append_current_exception_chain()`, `log_exception_and_maybe_append_cause()`, `loge_exception_append_cause_clear()`, `logw_exception_clear()`, plus log-level helpers.
- Dependencies/integration: uses Python traceback/cause APIs, SWIG pointer conversion, GLib `GString`, and Babeltrace thread-error append macros. `native_bt_component_class.i.hpp` relies on this for callback error translation.
- Risks/study notes: exception-chain semantics are subtle; a raised `bt2._Error` is special because it owns a moved native `bt_error`. Any mismatch in `_ptr` or traceback normalization would corrupt native error reporting rather than just Python-side behavior.
