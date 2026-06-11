# Research: sources/binutils-gdb/gdb/tui/tui-source.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-source.c`
Implements the source-code window, including source-file loading, line numbering, vertical scrolling, execution-point tracking, and dynamic response to line-number style changes. Central methods are `set_contents`, `do_scroll_vertical`, `maybe_update`, `display_start_addr`, and `show_line_number`; it depends on source caches, symtabs, frame/source lookup, location tracking, breakpoint matching, and CLI styling. This is the source-view analogue of the disassembly window and shares the generic `tui_source_window_base` update path. Risks are around partial source availability, filename/fullname matching for exec-point detection, and layout/width interactions when compact line-number margins are enabled.
