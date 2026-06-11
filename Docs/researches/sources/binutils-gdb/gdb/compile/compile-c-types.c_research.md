# Research: sources/binutils-gdb/gdb/compile/compile-c-types.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-c-types.c`
- Purpose: converts GDB C type objects into GCC C front-end types and exposes thin wrapper methods over the C plug-in ABI.
- Important symbols: `compile_c_instance::convert_type` is the cached entrypoint; helpers cover pointers, arrays, structs/unions, enums, funcs, ints, floats, void, bool, qualifiers, and complex numbers.
- Configuration/versioning: `compile_c_instance::m_default_cflags` is `-std=gnu11 -fno-exceptions -Wno-implicit-function-declaration`; plug-in version gates richer APIs such as named integer/float types and record alignment (`GCC_C_FE_VERSION_1/2`).
- Type semantics: arrays require constant zero lower bounds; dynamic upper bounds become VLA references using `c_get_range_decl_name`; unknown function return types and `TYPE_CODE_ERROR` both degrade to `int` with warnings.
- Integration role: this is the type half of C front-end interoperability, paired with symbol conversion in `compile-c-symbols.c`.
- Risks/study notes: unsupported type codes end in plug-in errors; recursive structs rely on early cache insertion; self-referential function types are explicitly not supported.
