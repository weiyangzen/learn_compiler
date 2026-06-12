# Research: sources/gcc/gcc/c-family/c-target.def

## Purpose
This `.def` file is the canonical hook specification for C-family front-end target behavior. It declares the members of the `gcc_targetcm` hook vector and documents what targets may override.

## Important APIs/Data Structures
- `HOOK_VECTOR (TARGETCM_INITIALIZER, gcc_targetcm)`: opens the hook-vector definition for the C-family target hook table.
- `DEFHOOK (handle_c_option, ...)`: target callback for front-end option handling.
- `DEFHOOK (objc_construct_string_object, ...)`: lets a target produce an Objective-C-compatible string object from a plain C string.
- `DEFHOOK (objc_declare_unresolved_class_reference, ...)`
- `DEFHOOK (objc_declare_class_definition, ...)`
- `DEFHOOK (string_object_ref_type_p, ...)`
- `DEFHOOK (check_string_object_format_arg, ...)`
- `DEFHOOK (c_preinclude, ...)`: target-supplied implicit preinclude header.
- `DEFHOOK (cxx_implicit_extern_c, ...)`: marks target-specific C++ file-scope functions as implicit `extern "C"`.

## Control Flow
- No runtime logic is implemented here.
- The file is consumed by macro-based generators. Depending on how the includer defines `DEFHOOK`, `DEFHOOKPOD`, and related macros, the same hook list becomes structure members, initializers, docs, or metadata.
- `HOOK_VECTOR_END (C90_EMPTY_HACK)` closes the generated vector.

## Dependencies
- `target-hooks-macros.h` for the hook-definition DSL.
- Default implementations referenced in the hook declarations, such as `default_handle_c_option`, `hook_bool_const_tree_false`, and `hook_constcharptr_void_null`.

## Integration Points
- Included by `sources/gcc/gcc/c-family/c-target.h` to build the `gcc_targetcm` struct layout.
- Paired with `sources/gcc/gcc/c-family/c-target-def.h` and the target-hook generator machinery to build default initializers.
- Objective-C and C++ front-end behavior can dispatch through these hooks when the target overrides them.

## Risks
- Because this file is macro-generated infrastructure, a small signature change can silently break all includers.
- Objective-C-related hooks default to `NULL` or trivial helpers, so callers must tolerate absent target support.
- Documentation and ABI-like struct layout are coupled; reordering hooks can have broad downstream impact.

## Test/Build Signals
- Compile-time generation is the main signal: all includers must successfully expand the hook list under different macro definitions.
- Hook signature mismatches should fail during compilation.
- Functional validation comes indirectly from target option handling, Objective-C string-object support, and implicit preinclude behavior in front-end tests.
