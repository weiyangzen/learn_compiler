# Research: sources/gcc/include/gcc-c-fe.def

## Purpose
This file is the declarative method list for the GCC C front-end interface used between GCC and GDB/libcc1-style consumers. Like `dwarf2.def`, it is not a standalone API by itself; it is included into a vtable definition with macros that map each entry into function-pointer members.

## Important APIs/data structures
The file enumerates the C FE entry points in a uniform `GCC_METHODn` form. The API covers symbol creation and binding (`build_decl`, `bind`, `tagbind`), type construction (`build_pointer_type`, `build_record_type`, `build_union_type`, `build_enum_type`, `build_function_type`, `int_type`, `char_type`, `float_type`, `void_type`, `bool_type`, `build_array_type`, `build_vla_array_type`, `build_qualified_type`, `build_complex_type`, `build_vector_type`), record/enum population (`build_add_field`, `build_add_enum_constant`, `finish_record_or_union`, `finish_record_with_alignment`, `finish_enum_type`), constants (`build_constant`), and error reporting (`error`).

## Control flow
The intended control flow is incremental declaration synthesis. A debugger or other client asks the FE to create types and declarations mirroring program symbols, inserts them into GCC's symbol tables, and finalizes compound types only after all members or enumerators are added. Version notes in comments show how later interfaces supersede earlier calls: `int_type_v0` and `float_type_v0` are deprecated in favor of versions that accept builtin names, and `finish_record_with_alignment` extends the earlier record-finalization contract.

## Dependencies
This file depends on the includer defining the `GCC_METHOD0` through `GCC_METHOD7` macros and on surrounding declarations from `gcc-c-interface.h`, including `gcc_decl`, `gcc_type`, `gcc_address`, `struct gcc_type_array`, and related enums.

## Integration points
Its primary consumer in this subset is `gcc-c-interface.h`, where the method list is expanded into `struct gcc_c_fe_vtable`. Implementations on the compiler side and callers on the debugger side must agree exactly on method order and signatures, making this file a central ABI definition.

## Risks
Because the file is effectively a vtable ABI manifest, reordering or changing signatures would break binary compatibility. The comments also encode important sequencing constraints, such as needing to finish records and enums after adding members; callers that violate that protocol may get malformed GCC types. Deprecation handling is another risk: legacy callers may still depend on v0 entry points.

## Test/build signals
The structure itself is an ABI-maintenance signal: new methods are appended, not inserted conceptually in the middle. Good validation includes compile-time checks that vtable layouts match expectations, integration tests that build representative C declarations through the API, and compatibility tests across FE versions 0, 1, and 2.
