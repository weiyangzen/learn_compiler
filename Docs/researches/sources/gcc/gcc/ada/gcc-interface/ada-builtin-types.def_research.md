# Research: sources/gcc/gcc/ada/gcc-interface/ada-builtin-types.def

## Purpose
Defines the builtin function type signatures that are unique to the GNU Ada front end, using GCC’s `builtin-types.def` macro protocol.

## Important APIs/Data Structures
- `DEF_FUNCTION_TYPE_1 (BT_FN_BOOL_BOOL, BT_BOOL, BT_BOOL)`
- `DEF_FUNCTION_TYPE_1 (BT_FN_PTR_SSIZE, BT_PTR, BT_SSIZE)`
- `DEF_FUNCTION_TYPE_2 (BT_FN_BOOL_BOOL_BOOL, BT_BOOL, BT_BOOL, BT_BOOL)`
- The file itself is data-by-macro, not executable code.

## Control Flow
- This file is included by another translation unit after defining `DEF_FUNCTION_TYPE_*` macros.
- Expansion registers symbolic builtin type IDs used later by Ada builtin declarations.
- There is no local logic beyond ordered macro invocations.

## Dependencies
- GCC builtin type infrastructure and primitive builtin type IDs like `BT_BOOL`, `BT_PTR`, `BT_SSIZE`.
- Consumers that map these symbolic type names into actual builtin declarations.

## Integration Points
- Direct companion to `ada-builtins.def`, which references these type IDs.
- Part of the GCC-interface builtin registration pipeline for GNAT-specific intrinsics like `likely`, `unlikely`, and `return_slot`.

## Risks
- Type-signature drift from the actual builtin semantics would misdeclare compiler intrinsics.
- Because this file is macro-driven, errors show up at include sites rather than here.

## Test/Build Signals
- Build signal is clean expansion in the compiler sources that include it.
- Functional confidence comes from tests exercising Ada builtins that depend on these exact signatures.
