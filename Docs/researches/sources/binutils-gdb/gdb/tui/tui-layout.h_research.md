# Research: sources/binutils-gdb/gdb/tui/tui-layout.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-layout.h`
Declares the layout object model: abstract `tui_layout_base`, leaf `tui_layout_window`, and composite `tui_layout_split`. It also exposes window-registration APIs, layout application/adjustment helpers, and iteration over known window names for completion/error reporting. This is the contract tying TUI window classes to the layout engine, with explicit semantics for cloning, sizing, removing/replacing windows, fingerprinting, and enumerating visible windows. Study focus should be on `set_height`/`set_width` propagation and the `layout_fingerprint` abstraction, because both are subtle and user-visible.
