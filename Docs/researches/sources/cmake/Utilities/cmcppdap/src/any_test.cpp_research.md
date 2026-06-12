# Research: sources/cmake/Utilities/cmcppdap/src/any_test.cpp

## Purpose
This file is the unit test suite for `dap::any`. It validates default state, primitive/object/custom-type storage, copy/move assignment, repeated reassignment, and reset behavior.

## Important APIs/Data Structures
- Local test type `dap::AnyTestObject` with `DAP_STRUCT_TYPEINFO` metadata.
- `TestValue<T>` specializations provide canonical values for typed test cases.
- `AnyT` typed test fixture checks both stored type identity and extracted value correctness.
- Tests cover `dap::null`, `integer`, `boolean`, `number`, `string`, `array<string>`, and a custom reflected struct.

## Control Flow
1. Simple tests validate explicit constructions for each supported category.
2. Typed tests instantiate a common battery over multiple stored types for copy/move construct and assignment paths.
3. `Reset` confirms that `dap::any` returns to its null state after `reset()`.

## Dependencies
- `dap/any.h`, `dap/typeof.h`, `dap/types.h`
- GoogleTest/GoogleMock

## Integration Points
- Exercises the `TypeInfo`/`TypeOf` system for custom struct storage.
- Provides regression coverage for containers and primitive wrappers defined in `types.h`.

## Risks
- The tests are strong on happy-path type matching but do not probe incorrect `get<T>()` usage or serialized round-trips through JSON.
- Custom type coverage is only one simple struct, so deeper nested metadata bugs could survive.

## Test/Build Signals
- This file is itself a direct test signal for `dap::any`.
- Successful typed-suite instantiation also confirms template compatibility for multiple stored categories.
