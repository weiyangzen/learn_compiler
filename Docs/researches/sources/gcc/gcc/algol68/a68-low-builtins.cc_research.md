# Research: sources/gcc/gcc/algol68/a68-low-builtins.cc

## Purpose
`a68-low-builtins.cc` installs GCC builtin declarations that the Algol 68 front end expects to exist during lowering. It fills gaps for rounding, floor, power, allocation, memory, and common math functions across `float`, `double`, and `long double`.

## Important APIs and data structures
- `local_define_builtin`: thin wrapper around `add_builtin_function`, `set_call_expr_flags`, and `set_builtin_decl`.
- `a68_install_builtins`: idempotent installer that checks `builtin_decl_explicit_p` before registering each builtin.
- Declared builtin families include `iround*`, `lround*`, `llround*`, `ifloor*`, `lfloor*`, `llfloor*`, `pow*`, `calloc`, `memcpy`, `memset`, `sqrt*`, trig functions, logs, and exponentials.
- Function types are built with `build_function_type_list`.

## Control flow
- Initialization is a linear sequence of `if (!builtin_decl_explicit_p(...))` guards.
- Each guarded block builds a function type, then calls `local_define_builtin`.
- The file does not lower user syntax directly; it prepares later lowering stages so they can emit builtin calls without re-declaring them.

## Dependencies
- GCC builtin and tree APIs from `tree.h`, `langhooks.h`, `function.h`, and related core headers.
- `a68.h` only for shared front-end inclusion conventions; most logic is GCC-native.

## Integration points
- Called from `a68_init` in `a68-lang.cc` after GCC common builtin nodes are created.
- Supports code emitted elsewhere in the Algol lowering pipeline, especially arithmetic, allocation, and memcpy/memset helpers.
- Registered builtins map either to direct backend expansion or to runtime library symbols such as `pow`, `sqrt`, `calloc`, and `memcpy`.

## Risks
- The `memcpy` registration passes `BUILT_IN_MEMSET` as the builtin code, which looks like a real wiring defect: it can overwrite the builtin slot and misidentify later `memcpy` calls.
- Builtin availability assumptions are hardcoded; if GCC renames or alters builtin enum coverage, the front end will drift.
- Flag choices (`ECF_CONST`, `ECF_NOTHROW`, `ECF_LEAF`) affect optimization and must match reality for correctness.

## Test/build signals
- Successful build signal is that `a68_install_builtins` runs during front-end init without duplicate-definition issues.
- Downstream signal appears when later lowering requests `builtin_decl_explicit(...)` and receives a usable declaration.
- The suspicious `memcpy`/`BUILT_IN_MEMSET` mismatch is a strong static review signal that this file warrants targeted build/runtime validation.
