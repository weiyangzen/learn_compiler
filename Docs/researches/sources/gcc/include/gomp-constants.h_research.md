# Research: sources/gcc/include/gomp-constants.h

## Purpose
This header defines the ABI-visible constant set shared between GCC and `libgomp` for OpenMP/OpenACC offloading, mapping behavior, async/device identifiers, task/target flags, launch argument encoding, dependency kinds, allocator/memspace identifiers, and related runtime protocol details.

## Important APIs/data structures
The largest structure is the `enum gomp_map_kind`, which encodes host/device mapping actions such as `GOMP_MAP_TO`, `GOMP_MAP_FROM`, `GOMP_MAP_TOFROM`, pointer and attach/detach cases, force/present variants, struct mappings, mapper sentinels, and internal-only compiler cases. Supporting macros define bit fields like `GOMP_MAP_FLAG_TO`, `GOMP_MAP_FLAG_FROM`, `GOMP_MAP_FLAG_SPECIAL_BITS`, and predicates such as `GOMP_MAP_COPY_TO_P`, `GOMP_MAP_ALWAYS_P`, and `GOMP_MAP_PRESENT_P`. The header also publishes async sentinels, device codes and remapped negative device IDs, task flags, target flags, OpenACC flags, version packing/unpacking helpers, launch argument packing macros, target-argument subfields, dependence type constants, predefined allocator/memspace ranges, `requires` flags, and interop constants.

## Control flow
Most logic is encoded as bitfields and predicate macros. GCC emits constants into generated code or runtime calls, and `libgomp` decodes them to decide allocation, transfer, attachment, wait behavior, device selection, task semantics, or plugin compatibility. The comments document several translation stages, such as `GOMP_MAP_ATTACH_DETACH` being rewritten during gimplification and user device IDs being remapped to avoid OpenMP conflicts.

## Dependencies
The header is mostly self-contained but semantically depends on multiple external contracts. Comments repeatedly note "keep in sync" requirements with `libgomp` headers, OpenACC/OpenMP public headers, plugin interfaces, and compiler internals like `BIT_NOT_EXPR`.

## Integration points
This file is a compiler/runtime ABI contract. GCC front ends and middle-end lowering use these constants when describing maps, tasks, target launches, and `requires` features; `libgomp` and device plugins decode the same values to implement runtime behavior.

## Risks
The biggest risk is contract drift. Many constants are mirrored in other headers and runtime components, and a mismatch would create runtime misbehavior that still compiles cleanly. The map-kind namespace is dense and bit-packed, so accidental overlap or incorrect predicate logic would be hard to diagnose. Negative device remapping is another subtle area where off-by-one handling can break standards compliance.

## Test/build signals
The numerous "keep in sync" comments are the clearest signal that binary compatibility matters. Validation should include compiler/runtime integration tests for representative map kinds, attach/detach flows, device selection, task flags, launch argument packing, and plugin version compatibility, plus static checks comparing mirrored constants across related headers.
