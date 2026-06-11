# Research: sources/binutils-gdb/gdb/compile/compile-loc2c.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-loc2c.c`
- Purpose: translates DWARF location/bounds expressions into C code that can be compiled and executed inside the inferior to compute addresses or dynamic sizes.
- Important symbols: `compute_stack_depth_worker` / `compute_stack_depth` analyze operand stack effects and branch labels; `do_compile_dwarf_expr_to_c` emits the actual stack-machine C; public entrypoints are `compile_dwarf_expr_to_c` and `compile_dwarf_bounds_to_c`.
- Emission model: creates a synthetic `__gdb_stack`, optional `__gdb_tmp`, label/goto structure for branches, and register access through mangled register fields in `__gdb_regs`.
- Supported semantics: many core DWARF ops, CFA/frame-base recursion, dereference via `__gdb_int_<mode>` typedefs, and a TLS special case that bails out to current-thread address lookup instead of faithfully interpreting the opcode stream.
- Dependencies/integration: uses `c_get_mode_for_size`, register-name mangling, DWARF readers, frame/CFA helpers, and feeds generated snippets into `generate_c_for_variable_locations`.
- Risks/study notes: unsupported ops hard-error; “cooked” registers are rejected; TLS handling is explicitly described as a hack; stack-depth consistency across branches is enforced and can error on malformed expressions.
