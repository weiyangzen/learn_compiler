# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/premature-dummy-frame-removal.py

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/premature-dummy-frame-removal.py`
Purpose: GDB Python unwinder that deliberately breaks normal backtracing at `break_bt_here`, used to reproduce premature dummy-frame removal issues. Key symbols: local Python `FrameId` class with `sp`/`pc` properties, `TestUnwinder(Unwinder).__call__` reading `pc` and `sp`, resolving the block/function name, and returning `create_unwind_info(fid)`. Dependencies/integration: uses the `gdb` Python API and registers globally; intended to run against `premature-dummy-frame-removal.c`. Risks/study notes: unlike the earlier script, it defines its own `FrameId` shape rather than importing `gdb.unwinder.FrameId`, so it is tightly coupled to what `create_unwind_info` accepts; matching is still based on hard-coded register names and the literal function name string.
