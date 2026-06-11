# Research: sources/binutils-gdb/gdb/tui/tui-regs.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-regs.h`
Declares `tui_register_info` and `tui_data_window`, the TUI register pane type. The window stores formatted register entries, current reggroup, computed column width/count, and the architecture of the displayed frame; methods cover scrolling, rerendering, group changes, and visible-range bookkeeping. Integration role is the typed interface used by hooks/layout code to refresh register content or switch groups. Study note: visibility is represented indirectly by `y > 0`, so render/layout code and data model are tightly coupled.
