# Research: sources/binutils-gdb/gdb/tui/tui-data.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-data.h`
Defines the base window abstraction `tui_win_info` and several behavioral mixins (`tui_noscroll_window`, `tui_nofocus_window`, `tui_oneline_window`, `tui_nobox_window`, `tui_always_visible_window`). Important members are the curses `handle`, geometry, highlighting state, virtual resize/render/scroll/focus hooks, and helpers for titles, centered text, and boxing metrics. This header is the type backbone for the whole TUI subsystem and exposes global window registries plus terminal/focus accessors. Risks center on the highly stateful inheritance design: subclasses must honor geometry, visibility, and scroll contracts correctly or layout/refresh bugs propagate widely.
