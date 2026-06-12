# Research: sources/gcc/gcc/config/arm/arm-mve-builtins-base.h

## Purpose
This header declares the exported `function_base` singletons for every Arm MVE builtin family. It is the public registry surface that lets the rest of the MVE builtin machinery refer to builtin semantics by stable symbol name rather than by class type.

## Important APIs/data structures
- Namespace `arm_mve::functions` contains `extern const function_base *const ...` declarations for all MVE builtin families, from scalar shifts through loads/stores, conversions, tuple ops, predicate ops, and scatter/gather forms.
- Each declaration corresponds to one concrete object definition created in `arm-mve-builtins-base.cc`.
- The file groups declarations implicitly by builtin family naming, making it the canonical symbol list for downstream tables.

## Control flow
The header itself has no runtime control flow. Its effect is to make the function-base registry visible so builder code can attach a semantic expander to each builtin group declared in the `.def` file.

## Dependencies
- Requires the definition of `function_base` from the broader MVE builtin framework.
- Must stay synchronized with object definitions emitted through the `FUNCTION(...)` macro in `arm-mve-builtins-base.cc`.

## Integration points
- Included by code that assembles MVE builtin groups and needs stable pointers to expansion behavior.
- Forms the naming bridge between declarative builtin entries and concrete lowering logic.

## Risks
- Missing declarations or stale names would break linkage or table construction.
- The sheer breadth of the list makes manual synchronization error-prone whenever new MVE intrinsics are added.

## Test/build signals
- Link-time or compile-time symbol mismatches are the usual failure mode.
- Successful MVE builtin table construction and intrinsic tests indirectly validate the declaration inventory.
