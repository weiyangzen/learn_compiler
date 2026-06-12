# Research: sources/gcc/gcc/m2/gm2-gcc/m2builtins.def

## Purpose
`m2builtins.def` is the Modula-2 declaration layer for GM2 builtin lookup and builtin-call construction. It exposes both compile-time builtin metadata queries and runtime tree-building helpers for common intrinsics.

## Important APIs/Data Structures
- Constant/type-info queries: `GetBuiltinConst`, `GetBuiltinConstType`, `GetBuiltinTypeInfoType`, `GetBuiltinTypeInfo`.
- Builtin function queries/building: `BuiltinExists`, `BuildBuiltinTree`.
- Specialized call builders: `BuiltinMemCopy`, `BuiltinMemSet`, `BuiltInAlloca`, `BuiltInIsfinite`, `BuiltinStrNCopy`.
- Uses `CDataTypes.CharStar`, `ConstCharStar`, and `gcctypes.location_t/tree`.

## Control Flow
The interface suggests three caller patterns:
1. Query simple builtin constants or metadata by name.
2. Ask whether a builtin exists on the current target.
3. Build call trees either by generic name lookup or dedicated wrappers for memory/string helpers and numeric predicates.

## Dependencies
- Directly depends on GCC tree/location types and C-string pointer aliases.
- Backed by `m2builtins.cc`, which in turn depends on many GCC and GM2 bridge facilities.

## Integration Points
- Used by semantic and codegen phases that recognize builtin procedures or constants.
- The type-info functions integrate with modules that expose floating-point model properties to user code.

## Risks
- Name-based lookup means caller spelling must exactly match the expected builtin or library alias.
- Target-specific availability is hidden behind the interface, so callers may need fallback strategies for missing builtins.

## Test/Build Signals
- Interface compatibility with `m2builtins.cc` and `m2builtins.h` is required.
- Useful tests cover constant lookup, builtin existence, and wrapper behavior for memory and floating-point helpers.
