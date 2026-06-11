# Research: sources/binutils-gdb/gdb/tui/tui-io.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-io.h`
Public interface for the TUI I/O subsystem. It exposes output helpers, mode setup/init hooks, readline redisplay, reverse-video/style application, the exported TUI `ui_out`, and the newline injection hook used after command submission. This header is consumed broadly across TUI window and interpreter code. Study note: `tui_apply_style` and `tui_set_reverse_mode` are presentation primitives, while `tui_setup_io` is a mode switch with significant hidden global-state effects.
