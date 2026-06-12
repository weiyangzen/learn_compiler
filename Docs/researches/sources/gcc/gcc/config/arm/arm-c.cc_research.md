# Research: sources/gcc/gcc/config/arm/arm-c.cc

## Purpose
This file provides ARM target support that depends on the C-family frontends: resolving overloaded ARM builtins, handling `#pragma GCC arm` and `#pragma GCC target`, emitting target-specific preprocessor macros, and attaching C-side EABI object attributes.

## Important APIs/data structures
- `arm_resolve_cde_builtin` validates direct CDE builtin calls, rewrites argument types with `VIEW_CONVERT_EXPR`, and preserves the user-facing return type.
- `arm_resolve_overloaded_builtin` is the main dispatcher for `TARGET_RESOLVE_OVERLOADED_BUILTIN`, routing to CDE or MVE resolvers.
- `arm_pragma_arm` handles string-based ARM pragmas, currently `arm_mve_types.h` and `arm_mve.h`.
- `arm_cpu_builtins` defines or undefines the large matrix of ACLE and ABI macros based on current target flags.
- `arm_pragma_target_parse` reparses target attributes, restores global options, and refreshes builtin macros when `#pragma GCC target` changes state.
- `arm_register_target_pragmas` installs target hooks and pragma handlers into `targetm`.

## Control flow
- CDE resolution starts by comparing actual and declared argument counts, then checking 128-bit width assumptions, inserting view conversions, building the call, and optionally converting the result back to the first polymorphic argument type.
- General overloaded resolution calls `arm_describe_resolver`; MVE calls are forwarded to `arm_mve::resolve_overloaded_builtin` and then rebuilt as direct function calls.
- `#pragma GCC target` updates global option nodes, reconfigures ARM globals, suppresses unused-macro warnings, regenerates target macros, and forces later per-function target reinitialization.
- Macro emission in `arm_cpu_builtins` is mostly a sequence of feature checks against `TARGET_*` and `arm_arch_*` globals.

## Dependencies
- GCC C-family frontend services such as `cpp_define`, `c_register_pragma`, `pragma_lex`, and target option nodes.
- ARM target globals and helpers from `arm-protos.h`, `tm_p.h`, and MVE namespace hooks.
- GCC tree builders like `build_function_call_vec`, `build1`, and `build_qualified_type`.

## Integration points
- Registers `targetm.resolve_overloaded_builtin` and `targetm.check_builtin_call`.
- Serves as the bridge between parsed C/C++ code and ARM-specific builtin expansion.
- Keeps the preprocessor macro environment synchronized with target pragmas, which affects headers like ACLE intrinsics.

## Risks
- CDE resolution assumes 128-bit arguments and relies on view conversions; unexpected frontend types can produce confusing diagnostics.
- Macro refresh during pragma changes depends on synchronized global option state; stale state would affect both preprocessing and later lowering.
- `#pragma GCC arm` only recognizes a narrow set of strings, so extensions require explicit parser work here.

## Test/build signals
- ACLE macro tests, pragma tests, and MVE/CDE overload tests are the strongest behavioral signals.
- Wrong target macro values would show up in preprocessor-driven tests long before RTL expansion.
- Build failures here typically indicate hook signature drift or missing ARM frontend declarations.
