# Research: sources/gcc/gcc/rust/backend/rust-builtins.cc

## Purpose
This implementation builds the Rust frontend’s view of GCC builtins: it materializes builtin type nodes, builtin attributes, builtin function declarations, and a Rust-intrinsic-to-GCC mapping table.

## Important APIs/Data Structures
- `BuiltinsContext::get()` and the constructor implement singleton setup.
- `define_function_type()` creates GCC function-type `tree`s from generated enum indexes and varargs metadata.
- `define_builtin_types()`, `define_builtin_attributes()`, and `define_builtins()` fill the arrays and function map declared in the header.
- `register_rust_mappings()` records direct Rust intrinsic aliases such as `sqrtf32 -> __builtin_sqrtf`.
- `lookup_simple_builtin()` and `lookup_gcc_builtin()` are the lookup path used by intrinsic compilation.

## Control Flow
- `BuiltinsContext::setup()` runs once from the constructor: define types, define attributes, define builtin declarations, then install Rust name mappings.
- `define_builtin_types()` expands `builtin-types.def`, using `define_function_type()` and `build_pointer_type()` helpers to populate `builtin_types[]`.
- `define_builtins()` expands `builtins.def`, calls `add_builtin_function`, registers each `built_in_function` with GCC, and stores the resulting `tree` in `builtin_functions`.
- During lookup, Rust intrinsic names are rewritten if needed and then resolved against the `builtin_functions` map.

## Dependencies
- Depends on GCC globals and helpers such as `lang_hooks.types.type_for_size`, `build_function_type_array`, `build_varargs_function_type_array`, `add_builtin_function`, `set_builtin_decl`, and builtin `.def` files.
- Uses `target.h` and `stringpool.h` for GCC target/type state and identifiers.
- Uses diagnostics utilities only minimally; most failures degrade by storing `error_mark_node`.

## Integration Points
- `rust-compile-intrinsic.cc` calls `lookup_simple_builtin()` before falling back to synthetic intrinsic handlers.
- The file bridges Rust intrinsic names to GCC middle-end builtins, so math/overflow/atomic behavior downstream depends on these mappings.
- `Context` initialization indirectly depends on builtin types already being compilable elsewhere in the backend.

## Risks
- If a return type resolves to `error_mark_node`, the builtin is silently marked unavailable; downstream code must detect that absence.
- The Rust mapping table is hand-maintained and currently focused on a subset of math and utility intrinsics.
- The implementation assumes GCC’s builtin macros and global type nodes are initialized correctly before singleton setup.

## Test/Build Signals
- `error_mark_node` propagation is the primary failure signal for unavailable builtin types.
- The file uses generated GCC `.def` sources heavily, so mismatches typically appear at compile time or as missing builtin lookups.
- The explicit mapping list and comments referencing Rust/LLVM sources signal compatibility intent but also reveal gaps where new intrinsics may still be unsupported.
