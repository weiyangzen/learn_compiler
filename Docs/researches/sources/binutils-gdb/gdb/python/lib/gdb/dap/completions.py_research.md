# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/completions.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/completions.py`
- Purpose: implements DAP `completions` by delegating to GDB MI `-complete`.
- Important symbols/config: converts client column/line via `import_column`/`import_line`, optionally selects a frame, slices the current line prefix, then maps MI `completion`/`matches` into DAP targets.
- Dependencies/integration/risks: uses `.frames.select_frame`, `.startup.exec_mi_and_log`, and completion trigger capabilities `[" ", "."]`; assumes `text.splitlines()[line - 1]` exists when `text` is non-empty, so malformed line indexes from the client would surface as Python exceptions.
