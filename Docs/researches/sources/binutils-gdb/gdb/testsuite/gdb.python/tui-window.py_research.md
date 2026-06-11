# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window.py`
Registers two Python TUI window types: working `"test"` via `TestWindow` and failing `"fail"` via `failwin`. It exercises title setting/deletion, render-time access to `width`/`height`, and the `gdb.events.tui_enabled` signal through global `tui_enabled`; the key risk is intentional error generation around invalid title deletion and failed constructors.
