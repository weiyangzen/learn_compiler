# Research: sources/binutils-gdb/gdb/tui/tui-status.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-status.c`
Implements the one-line TUI status bar and the higher-level `tui_show_frame_info` logic that drives status/source/disassembly refresh from the selected frame. `tui_status_window::make_status_line` packs target name, PID, SingleKey mode, focused window, function name, line number, and PC into the available width; `tui_get_function_from_frame` heuristically trims symbolic names; `tui_show_frame_info` updates `tui_location` and downstream windows only when status data changed. This is the main synchronization point between frame selection and visual position updates. Risks are mostly formatting/truncation heuristics and dependency on `find_frame_sal`/symbolic printing producing sensible data for all targets.
