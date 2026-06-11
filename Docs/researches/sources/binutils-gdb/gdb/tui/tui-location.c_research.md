# Research: sources/binutils-gdb/gdb/tui/tui-location.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-location.c`
Implements the single global `tui_location` tracker that stores the currently displayed file/function/line/address/architecture. `set_location` updates cached fields and triggers `tui_show_status_content` only when data actually changes; `set_fullname` converts a `symtab` to a full path or `"??"`. This object is shared state used by status, source, and disassembly windows to stay synchronized with execution location. Risk is low, but pointer/string comparisons are semantically important because redraw suppression depends on accurate change detection.
