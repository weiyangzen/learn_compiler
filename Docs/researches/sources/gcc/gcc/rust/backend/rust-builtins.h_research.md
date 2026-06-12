# Research: sources/gcc/gcc/rust/backend/rust-builtins.h

## Purpose
This header declares `BuiltinsContext`, the Rust frontend’s registry for GCC builtin types, builtin attributes, builtin function declarations, and Rust intrinsic name mappings.

## Important APIs/Data Structures
- `BuiltinsContext::get()` exposes a singleton used across backend lowering.
- `lookup_simple_builtin(const std::string&, tree*)` is the public query entrypoint for intrinsic-to-builtin resolution.
- Private enums `Type` and `Attr` are generated from `builtin-types.def` and `builtin-attrs.def`, providing stable indexes into `builtin_types[]` and `builtin_attributes[]`.
- `builtin_functions` stores declared GCC builtins by name; `rust_intrinsic_to_gcc_builtin` stores Rust-to-GCC name rewrites.

## Control Flow
- The first `get()` call constructs the singleton and triggers internal setup through the private constructor.
- Setup is staged through `define_builtin_types()`, `define_builtin_attributes()`, `define_builtins()`, and `register_rust_mappings()`.
- Later callers use `lookup_simple_builtin()` to consult Rust remappings first, then the GCC builtin table.

## Dependencies
- Includes GCC-facing headers `rust-tree.h`, `langhooks.h`, `tree.h`, and `selftest.h`.
- Pulls enum definitions from `builtin-types.def` and `builtin-attrs.def`.
- Uses GCC `tree` nodes as the persistent representation for types, attributes, and functions.

## Integration Points
- `rust-compile-intrinsic.cc` uses this API to satisfy `extern "rust-intrinsic"` items from existing GCC builtins.
- Type and attribute tables must stay consistent with GCC’s builtin-definition macros in `builtins.def`.
- The singleton is backend-global, so all Rust lowering paths share one builtin registry.

## Risks
- The design relies on generated enum order matching the parallel `builtin_types[]` and `builtin_attributes[]` arrays exactly.
- Initialization is hidden behind a singleton constructor, which makes ordering bugs subtle if GCC globals are not ready.
- Rust intrinsic coverage is explicitly partial; unsupported names fall through to other intrinsic handlers or errors.

## Test/Build Signals
- The file’s comments point to upstream Rust intrinsic tables and a gccrs issue, signalling active compatibility tracking rather than a closed feature set.
- Because builtin tables are generated from GCC `.def` files, build breakage is likely if those macros drift.
- There are no local tests here; correctness is validated indirectly when intrinsic compilation or builtin calls succeed downstream.
