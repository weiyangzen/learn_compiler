# Research: sources/binutils-gdb/gdb/tui/tui-regs.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-regs.c`
Implements the register window: formatting selected-frame registers, grouping them by reggroup, laying them out into columns, scrolling them, and highlighting value changes. Key routines are `tui_register_format`, `tui_register_info::update/rerender`, `tui_data_window::update_register_data`, `display_registers_from`, `check_register_values`, and the `tui reg` command with `next`/`prev` cycling and completion. Dependencies span frame/regcache/architecture APIs, register groups, curses rendering, and layout switching (`tui_regs_layout`). Risks include dependence on live target/frame availability, geometry-sensitive column calculations, and group/architecture changes invalidating cached content.
