# Research: sources/binutils-gdb/gdb/compile/compile.h

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile.h`
- Purpose: public compile-subsystem API and shared abstractions.
- Important symbols: `compile_i_scope_types` defines simple/raw/print-address/print-value wrapper modes; `compile_instance` wraps the generic GCC front-end context, type cache, symbol-error cache, scope, block, and front-end forwarding helpers.
- Key APIs: `eval_compile_command`, `compile_dwarf_expr_to_c`, `compile_dwarf_bounds_to_c`, `compile_print_value`, and exported `compile_cmd_element`.
- Integration role: common header joining CLI/orchestration, language-specific adapters, DWARF translators, and object loader/runner.
- Risks/study notes: `compile_instance` destructor destroys the underlying front-end context; cached type insertion tolerates duplicate identical mappings only, which is important for recursive-type handling.
