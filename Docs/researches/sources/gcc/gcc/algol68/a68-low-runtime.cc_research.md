# Research: sources/gcc/gcc/algol68/a68-low-runtime.cc

## Purpose
This file builds GCC declarations and call expressions for Algol 68 runtime helpers, mostly implemented in `libga68`. It centralizes the compiler-side ABI for generated libcalls.

## Important APIs/Data Structures
`enum a68_libcall_type` is the internal type vocabulary for runtime signatures.
`libcall_types[LCT_END]` caches GCC `tree` types for those logical runtime types.
`libcall_decls[A68_LIBCALL_LAST]` caches lazily-created `FUNCTION_DECL`s.
`a68_get_libcall(a68_libcall_fn libcall)` returns or creates the declaration for a runtime helper.
`a68_build_libcall(a68_libcall_fn libcall, tree type, int nargs, ...)` builds a call expression to a cached runtime helper.
Private helpers `get_libcall_type` and `build_libcall_decl` map logical signatures into GCC trees.

## Control Flow
Type construction is demand-driven: `get_libcall_type` fills `libcall_types` the first time a logical type is referenced.
Function declaration creation is also lazy: `a68_get_libcall` switches over `A68_LIBCALL_*` and expands `a68-low-runtime.def` into one case per helper.
Call construction is variadic and straightforward: collect arguments, call `build_call_expr_loc_array`, return the resulting `tree`.

## Dependencies
This file depends on GCC tree construction APIs, builtin type nodes, and `a68-low-runtime.def`.
It also depends on global Algol 68 scalar types such as `a68_char_type`.

## Integration Points
Nil checks in `a68-low.cc`, string comparison in `a68-low-strings.cc`, random-number standard prelude entries in `a68-low-prelude.cc`, and row/bounds checks elsewhere all route through this file.
The file is the compiler-side bridge between lowering logic and external runtime symbols.

## Risks
The ABI contract is brittle: any mismatch with `libga68` symbol names, arity, or parameter types will surface late.
`a68_build_libcall` ignores its `type` parameter, which means callers are trusted to request the right runtime helper rather than relying on a type conversion layer here.

## Test/Build Signals
Local correctness is signaled by the successful creation of declarations with the expected attributes such as `ECF_NORETURN` and `ECF_MALLOC`.
End-to-end signals are successful linking against `libga68` and correct runtime behavior of nil checks, bounds checks, allocation, random generation, and string comparison.

