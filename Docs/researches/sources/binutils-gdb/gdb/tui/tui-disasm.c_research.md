# Research: sources/binutils-gdb/gdb/tui/tui-disasm.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-disasm.c`
Implements the TUI disassembly window, including instruction rendering, forward/backward scroll address computation, and a small selftest. Key pieces are `tui_disassemble`, `tui_find_disassembly_address`, `tui_disasm_window::set_contents`, `maybe_update`, and `tui_get_low_disassembly_address`; the code depends on `gdb_print_insn`, symbol/section lookups, breakpoint/source-window APIs, styling output, and `tui_location`. Integration-wise this is the assembly counterpart to the source window, keeping the current PC visible and aligned while coping with variable-length instructions. Risks are complexity in backward disassembly heuristics, dependence on symbol/section anchors for safe reverse navigation, and truncated/incomplete line sets when disassembly hits memory errors.
