# Research: sources/gcc/libgcc/unwind-dw2-execute_cfa.h

## Purpose
This header is the inlined execution engine for DWARF Call Frame Address (CFA) instructions. `unwind-dw2.c` includes it twice to produce a generic interpreter and a specialized fast path with constant alignment parameters.

## Important APIs/Data Structures
- Operates on `_Unwind_FrameState *fs` and `struct _Unwind_Context *context`.
- Updates `fs->regs`, including register save rules, CFA mode, CFA offset/register, and remembered states.
- Consumes DWARF CFA opcodes such as `DW_CFA_advance_loc`, `DW_CFA_offset*`, `DW_CFA_restore*`, `DW_CFA_def_cfa*`, `DW_CFA_expression`, `DW_CFA_remember_state`, and `DW_CFA_restore_state`.
- Relies on surrounding macros/functions like `DATA_ALIGN`, `CODE_ALIGN`, `read_*`, `read_uleb128`, `read_sleb128`, and `UNWIND_COLUMN_IN_RANGE`.

## Control Flow
- The interpreter walks CFA instructions until it reaches the requested PC range.
- High-bit opcode classes handle the compact `advance_loc`, `offset`, and `restore` forms quickly.
- The switch body handles full-width opcodes, mutating frame-state rules as the call-frame program evolves.
- Remember/restore state is implemented through dynamically allocated `frame_state_reg_info` snapshots linked via `prev`.

## Dependencies
- Not compiled standalone; it must be included from `unwind-dw2.c` after defining `DATA_ALIGN` and `CODE_ALIGN`.
- Depends on DWARF opcode constants from `dwarf2.h` and helper functions/types from the surrounding compilation unit.

## Integration Points
- This is the core decoder used by `uw_frame_state_for` to interpret both CIE and FDE instruction streams.
- The specialized inclusion lets the main unwinder optimize for GCC’s common `code_align == 1` and target-default data alignment case.

## Risks
- Because this code mutates symbolic register rules rather than final values, small decode mistakes propagate into incorrect caller contexts.
- `remember_state`/`restore_state` handling is stateful and allocation-sensitive.
- The stop condition compares against `context->ra` and signal-frame adjustments; any mismatch with return-address semantics can off-by-one the unwind state.

## Test/Build Signals
- Validated indirectly through DWARF exception handling, backtrace, and frame-unwind tests.
- Specialized and generic inclusions should both compile cleanly under different target alignment settings.
