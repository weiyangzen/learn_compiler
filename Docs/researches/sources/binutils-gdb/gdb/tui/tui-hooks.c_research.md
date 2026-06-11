# Research: sources/binutils-gdb/gdb/tui/tui-hooks.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-hooks.c`
Registers TUI reactions to core GDB events and observers. It updates source/register/status windows on objfile loads, register changes, breakpoints, inferior exit, prompt display, stop events, context changes, and symtab changes; `tui_attach_detach_observers` centralizes token-based attachment, while `tui_refresh_frame_and_register_information` batches actual redraw work. This file is the event bridge between the debugger core and TUI presentation state. Risks include deferred-update flag logic (`from_stack`, `from_source_symtab`) becoming stale, and the obsolete-but-required `deprecated_print_frame_info_listing_hook` contract.
