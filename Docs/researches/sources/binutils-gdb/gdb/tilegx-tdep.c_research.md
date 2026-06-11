# Research: sources/binutils-gdb/gdb/tilegx-tdep.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tilegx-tdep.c`
Purpose: core TILE-Gx architecture support: register definitions, return/argument ABI, prologue decoding, frame unwinding, longjmp support, breakpoint/write-PC behavior, and architecture registration. Important symbols/config: `tilegx_frame_cache`, `reverse_state`, `tilegx_reverse_regs`, `template_reverse_regs`, `tilegx_analyze_prologue`, `tilegx_skip_prologue`, `tilegx_push_dummy_call`, `tilegx_return_value`, `tilegx_write_pc`, `tilegx_frame_unwind`, and `tilegx_gdbarch_init`; it also defines the `{ bpt ; nop }` breakpoint bundle and the syscall-restart `faultnum` workaround. Dependencies: `opcode/tilegx.h` instruction decoding, DWARF/frame infrastructure, regcache, OSABI hooks, and `tilegx-tdep.h`. Integration: this is the main non-OS-specific TILE-Gx backend, later refined by Linux support. Risks/study notes: prologue analysis is heuristic and bundle-decoder driven, with comments noting hacks around epilogue/prologue detection; `tilegx_write_pc` deliberately changes `faultnum` to suppress kernel syscall restart side effects, which is subtle but critical for correctness after PC edits.
