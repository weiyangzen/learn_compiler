# Research: sources/binutils-gdb/gdb/s12z-tdep.c

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/s12z-tdep.c`
- Purpose: S12Z target-dependent backend for GDB: register naming/types, prologue-based unwinding, breakpoint definition, return-value ABI, and a maintenance command for BDCCSR.
- Important symbols/configuration:
  - Register remapping: `reg_perm`, `inv_reg_perm`, because GDB register numbering differs from opcode enum ordering.
  - Prologue helpers: `mem_read_abstraction`, `push_pull_get_stack_adjustment`, `s12z_frame_cache`.
  - Frame unwinder: `s12z_frame_unwind` using `trad_frame_cache`.
  - CCW presentation: `ccw_bits`, `s12z_print_ccw_info`, custom `print_registers_info`.
  - ABI: `s12z_return_value`, `s12z_extract_return_value`.
  - Command hook: `show_bdccsr_command`.
- Dependencies/integration:
  - Uses S12Z decoder APIs (`decode_s12z`, operand classes from `opcodes/s12z-opc.h`) to interpret prologue instructions.
  - Hooks into gdbarch for register naming/types, prologue skipping, unwinding, return values, and breakpoint byte.
  - Explicitly avoids DWARF unwinder because producer CFI is said to be buggy.
- Risks:
  - Prologue analysis is heuristic and only tracks a limited instruction subset (`push`, `pull`, `lea`, some branch handling).
  - Register numbering indirection means mistakes in `reg_perm`/`inv_reg_perm` would be systemic.
  - Return-value handling only supports scalar-like values up to 4 bytes; larger/aggregate values fall back to struct convention.
- Study notes:
  - This file is a good example of a backend that relies on instruction decoding because debug/unwind metadata is unreliable.
  - CCW pretty-printing is user-facing polish layered on top of raw register access.
