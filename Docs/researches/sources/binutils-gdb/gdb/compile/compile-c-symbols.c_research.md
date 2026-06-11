# Research: sources/binutils-gdb/gdb/compile/compile-c-symbols.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-c-symbols.c`
- Purpose: converts GDB C symbols and minimal symbols into GCC plug-in declarations/bindings during oracle callbacks.
- Important symbols: `c_symbol_substitution_name` produces `__<name>_ptr` for local-variable address substitutions; `gcc_convert_symbol` is the main symbol oracle; `gcc_symbol_address` resolves function addresses for the front-end.
- Conversion behavior: `convert_one_symbol` branches on `loc_class` to emit typedefs, labels, functions, constants, globals by address, or locals via substitution names. `LOC_COMPUTED` locals go through substitution; unresolved globals are read through `read_var_value`.
- Local-variable integration: `generate_vla_size` emits dynamic bound helpers for VLA-related types; `generate_c_for_for_one_variable` asks computed symbol ops to emit C that computes local addresses; `generate_c_for_variable_locations` walks outward lexical blocks, honoring shadowing with a set.
- Dependencies/integration: heavily coupled to `compile_c_instance::plugin()`, DWARF location helpers, symbol/block lookup, and the C source wrapper in `compile-c-support.c`.
- Risks/study notes: many symbol classes are rejected with hard errors (`LOC_CONST_BYTES`, optimized-out vars, common blocks); unresolved/TLS-like access falls back to current-thread/current-frame semantics; shadowing is name-based, not symbol-identity-based.
