# Research: sources/binutils-gdb/gdb/tui/tui-location.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-location.h`
Declares `tui_location_tracker` and the global `tui_location` instance. The class exposes setters for full location or just symtab, plus accessors for address, architecture, file name, procedure name, and line number. It is a compact shared-state API rather than a rendering component. Study note: many TUI modules read from this singleton instead of querying frames directly, so it is central to understanding cross-window consistency.
