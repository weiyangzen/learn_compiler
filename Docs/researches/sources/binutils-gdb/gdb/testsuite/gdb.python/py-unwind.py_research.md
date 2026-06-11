# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind.py`
Exercises GDB’s Python unwinder API end-to-end: `TestUnwinder` builds `FrameId`/`unwind_info`, probes register lookup by name and number, and intentionally records API error strings in globals like `add_saved_register_errors` and `read_register_error`. It also registers helper unwinders (`simple_unwinder`, `validating_unwinder`, `bad_object_unwinder`) to capture `PendingFrame` metadata and bad-return-object behavior; major risk is hard-coded AMD64 frame/register assumptions and broad exception swallowing that converts failures into “no unwind”.
