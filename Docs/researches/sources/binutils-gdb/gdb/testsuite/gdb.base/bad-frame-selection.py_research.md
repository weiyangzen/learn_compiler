# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bad-frame-selection.py

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bad-frame-selection.py`
Purpose: GDB Python pretty-printer extension that can deliberately invalidate the frame cache during printing. Important symbols are global `invalidate`, `FooPrinter.to_string`, and `gdb.invalidate_cached_frames()`; the key risk under study is GDB reentrancy and frame-cache consistency.
