# Research: sources/babeltrace/src/bindings/python/bt2/bt2/error.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/error.py`
Purpose: Python exception surface for native Babeltrace errors, including structured cause inspection. Important symbols: `ComponentClassType`, `_ErrorCause` and its component/component-class/message-iterator specializations, `_Error`, `_MemoryError`, and `_create_error_cause_from_ptr()`. Dependencies/integration: consumes thread-local native error state via `native_bt.current_thread_take_error()`, formats via native helpers, and reconstructs cause objects eagerly so later access does not depend on a live native error handle. Risks/study notes: destructor semantics matter because `_Error` may either release the native error or let outer native code reclaim it; visible type annotation issue: `_ComponentClassErrorCause.component_class_name` is annotated as `int` even though it stores a class name string from native code.
