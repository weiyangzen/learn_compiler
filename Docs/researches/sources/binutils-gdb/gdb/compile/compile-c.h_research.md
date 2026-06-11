# Research: sources/binutils-gdb/gdb/compile/compile-c.h

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-c.h`
- Purpose: public C-front-end declarations for compile support.
- Important symbols: `compile_c_instance` subclasses `compile_instance`, owns `gcc_c_plugin`, sets symbol/address callbacks in its constructor, and exposes `convert_type`.
- Exposed helpers: `generate_c_for_variable_locations`, `c_get_mode_for_size`, `c_get_range_decl_name`, and `c_symbol_substitution_name`.
- Configuration: wraps `enum gcc_qualifiers` with `DEF_ENUM_FLAGS_TYPE`; includes `gcc-c-plugin.h` as the ABI bridge.
- Integration role: shared contract between C support/source synthesis/type conversion/DWARF-location translation.
- Study notes: constructor wiring makes callback registration automatic; default C flags are private static state defined in `compile-c-types.c`.
