# Research: sources/gcc/gcc/builtin-types.def

## Purpose
`builtin-types.def` is GCC's declarative catalog of type nodes used when declaring built-in functions. It defines primitive builtin-relevant types, derived pointer types, fixed-arity function signatures, and variadic function signatures through includer-supplied macros. The file centralizes builtin type vocabulary so builtin registration code can refer to compact enums instead of reconstructing trees repeatedly.

## Important APIs/data structures
- Required inclusion-time macros:
  `DEF_PRIMITIVE_TYPE`, `DEF_FUNCTION_TYPE_0...N`, `DEF_FUNCTION_TYPE_VAR_0...N`, and `DEF_POINTER_TYPE`.
- Primitive type inventory includes:
  core scalar types such as `BT_VOID`, `BT_INT`, `BT_UINT`, `BT_LONG`, `BT_LONGLONG`, floating and decimal floating families, complex variants, pointer families, `size_t`/`ssize_t`, string types, `va_list` representations, and sized integer pseudo-types like `BT_I1`, `BT_I2`, `BT_I4`, `BT_I8`, and `BT_I16`.
- Derived pointer definitions such as `BT_PTR_UINT`, `BT_PTR_LONG`, `BT_PTR_PTR`, and pointer-to-function forms like `BT_PTR_FN_VOID_PTR` and `BT_PTR_FN_VOID_VAR`.
- Large function-type inventory expressed by names like `BT_FN_INT_INT`, `BT_FN_VOID_PTR_SIZE`, `BT_FN_FLOAT_FLOAT_FLOAT`, and many variadic forms such as `BT_FN_INT_CONST_STRING_CONST_STRING_VAR`.
- The underlying tree-producing expressions reference GCC global type nodes and constructors such as `void_type_node`, `boolean_type_node`, `build_pointer_type`, `build_qualified_type`, `build_complex_type`, `builtin_type_for_size`, and `lang_hooks.types.type_for_mode`.

## Control flow
Like `builtin-attrs.def`, this file has no runtime control flow. Its behavior is the ordered expansion of declarative macros when included by another translation unit.

The structure is staged:
- First it defines primitive and target-sensitive base types.
- Next it defines derived pointer types that depend on those bases.
- It then emits a very large catalog of fixed-arity function signatures grouped by argument count.
- Finally it emits variadic signatures and a few late helper pointer/function combinations that depend on earlier function-type enums.

The ordering matters because later definitions reuse earlier enum names as operands. For example, pointer-to-function definitions depend on function-type enums having already been emitted.

## Dependencies
- Relies on includer-provided macros to materialize the actual GCC `tree` objects or tables keyed by the enums.
- Depends on GCC global type nodes and target/language hooks, including `lang_hooks.types.type_for_mode`, `targetm.unwind_word_mode()`, `ptr_mode`, and many predefined `*_type_node` globals.
- Uses constructors that may yield `error_mark_node` when optional target types are unavailable, as seen for `uint128`, `bfloat16`, `float16`, `float128`, `dfloat*`, and related complex/pointer variants.

## Integration points
- Serves builtin declaration code that needs canonical type signatures for GCC builtins across languages and targets.
- Encodes target-conditional availability directly in the type expressions, allowing downstream builtin registration to share one declarative source while still reflecting per-target type support.
- Supports library-style builtins, math builtins, diagnostics/IO builtins, varargs builtins, OpenMP-related callbacks, and low-level memory/volatile access builtins through the breadth of function signatures present.

## Risks
- The file is macro-contract-heavy and order-dependent. An includer that defines only a subset of the required `DEF_FUNCTION_TYPE_*` arities, or defines them inconsistently, will break compilation or produce incomplete builtin type tables.
- Optional target types degrade to `error_mark_node`, so downstream code must tolerate unavailable builtin signatures on some targets instead of assuming every enum names a valid concrete type.
- The inventory is large, and naming is the only structural guide. Misnaming or reordering entries can create hard-to-spot declaration mismatches in builtin registration code.
- Because function signatures are declared centrally, any ABI-sensitive change here can affect many builtins simultaneously.

## Test/build signals
- The file currently contains 596 `DEF_` expansions, showing it is a major build-time source of builtin type metadata rather than a small helper list.
- The comments define precise semantic expectations for fixed-arity versus variadic macros, which suggests includers are expected to generate distinguishable tree forms for `f(T)` versus `f(T, ...)`.
- Repeated use of `error_mark_node` is an explicit build-time signal that unsupported target types are expected and handled deliberately rather than treated as exceptional failures.
