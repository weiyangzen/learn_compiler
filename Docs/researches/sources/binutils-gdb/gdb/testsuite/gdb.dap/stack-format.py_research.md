# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/stack-format.py

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/stack-format.py`
Purpose: frame-filter/decorator for the stack-format test. `ElidingIterator` wraps frames and, upon reaching `function`, elides the next three frames using `DAPFrameDecorator.elided()`, then registers itself in `gdb.frame_filters`. Study note: this is debugger-side customization logic specifically for DAP stack rendering.
