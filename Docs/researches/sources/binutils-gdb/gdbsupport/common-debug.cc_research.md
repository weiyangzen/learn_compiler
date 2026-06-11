# Research: sources/binutils-gdb/gdbsupport/common-debug.cc

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/common-debug.cc`
- Purpose: basic debug-print wrappers and module/function-prefixed logging support.
- Important symbols: global `show_debug_regs`; `debug_printf`, `debug_prefixed_printf`, `debug_prefixed_vprintf`.
- Dependencies: `common-debug.h`; client-supplied `debug_vprintf`; global `debug_print_depth`.
- Integration role: shared debug logging layer used by support code and target backends.
- Risks/study notes: output policy is split between this file and client implementations; prefix formatting depends on external `debug_print_depth`.
