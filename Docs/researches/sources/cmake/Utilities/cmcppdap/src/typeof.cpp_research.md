# Research: sources/cmake/Utilities/cmcppdap/src/typeof.cpp

## Purpose
This file implements the global type registry and built-in `TypeOf<T>` specializations for cppdap core types. It owns built-in `TypeInfo` singletons, manages lifetime for dynamically registered descriptors, and exposes initialize/terminate hooks.

## Important APIs/Data Structures
The internal `TypeInfos` singleton stores `BasicTypeInfo` instances for `boolean`, `string`, `integer`, `number`, `object`, and `any`, plus a custom `NullTI` and a `std::vector<std::unique_ptr<TypeInfo>>` for delete-on-exit descriptors. Public entry points are `TypeOf<...>::type()`, `TypeInfo::deleteOnExit(TypeInfo*)`, `initialize()`, and `terminate()`.

## Control Flow
`TypeInfos::get()` constructs the singleton in manually aligned static storage. The registry uses an internal reference count: `initialize()` increments it, `terminate()` decrements it, and the `Instance` wrapper releases the initial reference at process teardown. `TypeInfo::deleteOnExit()` pushes dynamically allocated type descriptors into the registry-owned vector so they are reclaimed with the singleton.

## Dependencies
It depends on `dap/typeof.h`, `<atomic>`, `<memory>`, and `<vector>`. It also relies on the base `TypeInfo` API and asserts/in-place construction semantics declared elsewhere.

## Integration Points
Generated protocol tables, user-defined `DAP_STRUCT_TYPEINFO` registrations, `dap::any`, and serializer code all use these `TypeOf<T>` lookups. `session.cpp` depends on stable `TypeInfo` pointers for dispatch keys and buffer construction sizes.

## Risks
The custom singleton and reference counting avoid static initialization order issues but make lifetime more subtle than a plain function-local static. If `initialize()`/`terminate()` calls are unbalanced or concurrent use assumptions change, registry teardown bugs could surface late in process shutdown.

## Test/Build Signals
`typeinfo_test.cpp`, `variant_test.cpp`, session tests, and any serialization path indirectly validate this registry. The file is foundational enough that breakage would usually appear as widespread type lookup or destruction failures.
