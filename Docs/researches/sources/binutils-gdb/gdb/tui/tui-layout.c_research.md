# Research: sources/binutils-gdb/gdb/tui/tui-layout.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-layout.c`
Implements TUI layout definition, application, resizing, registration, and built-in layout commands. Major pieces are global layout registries, `tui_apply_current_layout`, the recursive `tui_layout_split`/`tui_layout_window` application logic, window factory registration via `known_window_types`, and parsing for `tui new-layout`; built-in layouts include `src`, `asm`, `split`, and two hidden regs variants. This file is the structural core that decides which windows exist, how big they are, and when they are destroyed/recreated. Risks are complexity in min/max/weight reconciliation, command-window size preservation heuristics based on layout fingerprints, shared-border accounting, and dynamic layout mutation that can delete focused windows or user-defined factories if handled incorrectly.
