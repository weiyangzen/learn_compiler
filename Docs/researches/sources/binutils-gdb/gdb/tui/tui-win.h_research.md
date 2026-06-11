# Research: sources/binutils-gdb/gdb/tui/tui-win.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-win.h`
Public declarations for generic TUI window operations and settings. It exposes focus/refresh/resize helpers, current border character/attribute globals, initialization and screen-size hooks, the root `tui` command list accessor, and feature flags like `compact_source`, `tui_enable_mouse`, `style_tui_current_position`, and `tui_left_margin_verbose`. This header is imported widely across the TUI stack. Study note: much of the TUI’s runtime behavior is controlled through these exported globals rather than encapsulated objects.
