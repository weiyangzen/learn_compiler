# Research: sources/binutils-gdb/gdb/tui/tui-disasm.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-disasm.h`
Declares `tui_disasm_window`, a `tui_source_window_base` specialization for assembly listings. It overrides breakpoint-location matching, incremental update policy, empty-content rendering, start-address reporting, vertical scrolling, and content generation; `tui_disasm_win()` provides a checked accessor from `tui_win_list`. This header defines the interface the rest of the TUI uses when switching layouts or updating execution position in assembly view. Study note: the window participates in the same source-window framework as source listings, so understanding `tui_source_window_base` is necessary to see how highlighting and breakpoint markers are shared.
