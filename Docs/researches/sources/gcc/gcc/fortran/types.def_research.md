# Research: sources/gcc/gcc/fortran/types.def

## Purpose

This definition file provides the Fortran frontend with a curated subset of GCC builtin type descriptors. It is intended for macro-driven inclusion rather than standalone compilation, letting the includer materialize primitive types, pointer types, fixed-arity function types, and varargs function types needed for Fortran builtins.

## Important APIs/Data Structures

- `DEF_PRIMITIVE_TYPE (ENUM, TYPE)` maps symbolic builtin-type IDs such as `BT_INT`, `BT_I8`, or `BT_CONST_VOLATILE_PTR` to `tree` type expressions.
- `DEF_POINTER_TYPE (ENUM, TYPE)` defines pointer aliases layered on previously defined type IDs, such as `BT_PTR_LONG` and `BT_PTR_FN_VOID_PTR`.
- `DEF_FUNCTION_TYPE_N` and `DEF_FUNCTION_TYPE_VAR_N` encode function signatures by symbolic return and argument type IDs.
- The type expressions rely on GCC frontend/global nodes and helpers such as `void_type_node`, `integer_type_node`, `ptr_type_node`, `builtin_type_for_size`, `build_pointer_type`, `build_qualified_type`, and `lang_hooks.types.type_for_mode`.

## Control Flow

There is no executable control flow in the file itself. The effective flow is driven by the includer:

1. The includer defines the `DEF_*` macros.
2. This file is included.
3. Macro expansion emits whatever declarations, enum tables, or initialization logic the includer wants.

Ordering matters. Primitive types appear before pointer and function signatures that reference them, allowing later entries to depend on earlier symbolic IDs.

## Dependencies

- GCC `tree` type nodes and type builders.
- Target-sensitive mode lookup via `lang_hooks.types.type_for_mode`.
- Machine-width constants such as `BITS_PER_UNIT`.
- The macro contract documented in the header comment; without it, inclusion fails at preprocess time.

## Integration Points

- Serves as a Fortran-specific companion to `builtin-types.def`, reducing the surface area exposed to the Fortran frontend.
- Integrates with builtin registration code that wants a stable symbolic vocabulary like `BT_FN_VOID_PTR` or `BT_FN_BOOL_VPTR_I8_I8`.
- Encodes signatures for runtime/library hooks, including OpenMP-style callback signatures via entries like `BT_PTR_FN_VOID_PTR` and higher-arity `BT_FN_VOID_OMPFN_*` definitions.

## Risks

- The file is highly order-dependent; introducing a function or pointer type before its referenced symbolic type would break includers.
- It assumes target hook consistency for mode-derived types such as `BT_WORD` and `BT_PTRMODE`; target changes can silently alter the resulting ABI-level type mapping.
- Macro-driven design means errors surface at inclusion sites, which can make diagnostics indirect.
- Because it is a subset of a broader builtin-type catalog, divergence from `builtin-types.def` can cause frontend-specific inconsistencies if new builtin signatures are added in one place but not the other.

## Test/Build Signals

- The file is validated indirectly by successful preprocessing/compilation of includers in the Fortran frontend.
- Breakage typically appears as missing macro definitions, invalid `tree` type expressions, or downstream builtin registration failures.
- There is no standalone unit test here; confidence comes from frontend builds and tests that exercise builtin declaration setup.
