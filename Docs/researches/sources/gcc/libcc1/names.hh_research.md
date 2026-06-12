# Research: sources/gcc/libcc1/names.hh

## Purpose
This header declares one `const char *` symbol per libcc1 remote method for both the C and C++ front-end APIs. It exists so those symbols can be referenced as template parameters when generating RPC forwarding stubs.

## Important APIs/Data Structures
- Macro-generated declarations for all `GCC_METHOD*` entries.
- Namespace organization:
  - `namespace cc1_plugin::c`
  - `namespace cc1_plugin::cp`
- Inputs are `gcc-c-fe.def` and `gcc-cp-fe.def`.

## Control Flow
1. The header defines macros so each `.def` record expands into an `extern const char *N;` declaration.
2. It includes the C method-definition file inside namespace `c`.
3. It includes the C++ method-definition file inside namespace `cp`.
4. `names.cc` later provides the matching definitions.

## Dependencies
- Depends on the `.def` files being available with the expected macro vocabulary.
- Does not itself include string headers because it exposes raw `const char *` declarations only.

## Integration Points
- Consumed by `libcc1.cc` and `libcp1.cc` when building their RPC vtables.
- Pairs with `rpc.hh`, which uses these names as compile-time references to runtime method strings.

## Risks
- Any API addition in the `.def` files must be compatible with the fixed `GCC_METHOD0/1/2/3/4/5/7` macro set used here.
- Template users depend on stable symbol linkage; accidental ODR or namespace changes would break linking or instantiation.

## Test/Build Signals
- Header-level build signal: changes in `.def` files can trigger widespread recompilation through this header.
- Link-time signal: missing definitions in `names.cc` are caught when users instantiate RPC tables.
- Runtime signal is indirect but critical because method-name mismatches stop cross-process dispatch.
