# Research: sources/binutils-gdb/gdb/compile/compile-c-support.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-c-support.c`
- Purpose: builds C/C++ wrapper source around user `compile` input, loads the libcc1 front-end entrypoints, emits macros/register structs, and dispatches to C vs C++ policy objects.
- Important symbols: `c_get_mode_for_size` maps byte sizes to GCC `__mode__` names; `c_get_range_decl_name` creates stable synthetic identifiers for dynamic bounds; `c_get_compile_context` / `cplus_get_compile_context` lazily `dlopen` the front-end library and construct `compile_instance`s.
- Wrapper generation: `generate_register_struct` materializes only referenced registers into `__gdb_regs`; `write_macro_definitions` replays in-scope macros except command-line defines; `compile_program::compute` assembles typedefs, variable-location code, pragmas, macro defs, user code, and optional print-value plumbing.
- C vs C++ differences: C uses `#pragma GCC user_expression` and `memcpy` with `__auto_type`; C++ uses push/pop pragmas, `<cstring>`/`<bits/move.h>`, `std::add_pointer`/`remove_cv`, and `__builtin_addressof` for address-print mode.
- Integration role: central source synthesizer used by `c_compute_program` / `cplus_compute_program`, relying on variable-location code from `generate_c_for_variable_locations`.
- Risks/study notes: size-to-mode support is hardcoded to 1/2/4/8 bytes; register field emission intentionally avoids `type_print` because inferior-visible typedefs may be missing; raw scope bypasses local-variable/register scaffolding.
