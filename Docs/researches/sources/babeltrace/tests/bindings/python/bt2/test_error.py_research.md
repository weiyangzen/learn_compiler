# Research: sources/babeltrace/tests/bindings/python/bt2/test_error.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_error.py`
- Purpose: validates how Python binding exceptions map to `bt2._Error` and its cause chain.
- Important symbols: failing source/message-iterator/query classes, `_run_failing_graph()`, and `_check_common_cause()`.
- Coverage: current-thread error stealing, error length/iteration/indexing, exception chaining (`raise ... from e`), specific cause subclasses (`_ComponentErrorCause`, `_ComponentClassErrorCause`, `_MessageIteratorErrorCause`), and string rendering.
- Dependencies: `bt2`, `pytest`, and `bt2.native_bt.current_thread_take_error()`.
- Integration role: this file is a cross-layer contract test between Python exceptions and the underlying native error stack/cause model.
- Risks/study notes: cause ordering and exact count are partly asserted, so internal error-stack construction changes can be disruptive; the tests intentionally depend on private cause classes and native error ownership semantics.
