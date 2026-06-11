# Research: sources/binutils-gdb/gdb/tui/tui-source.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-source.h`
Declares `tui_source_window`, another `tui_source_window_base` specialization. It adds source-specific behaviors like filename-based visibility checks, line-number margin width, line-number rendering, and a style observer token for line-number appearance changes. This header exposes the source window accessor and the contract used by status/layout code to update source view. Study note: `extra_margin()` comes from `m_digits`, so compact-source mode changes both presentation and available source text width.
