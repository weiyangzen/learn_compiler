# Research: sources/cmake/Utilities/cmcppdap/src/variant_test.cpp

## Purpose
This file tests the dap `variant` container with both primitive and custom structured alternatives. It checks construction, assignment, querying, extraction, and compile-time admissibility.

## Important APIs/Data Structures
It defines `VariantTestObject` with `DAP_STRUCT_TYPEINFO`, then exercises `dap::variant<dap::integer, dap::boolean, dap::VariantTestObject>`. Key APIs are `is<T>()`, `get<T>()`, assignment from an alternative, and static `accepts<T>()`.

## Control Flow
The tests verify default construction chooses the first alternative, explicit construction selects the matching stored type, reassignment switches active alternatives correctly, and `accepts<T>()` returns true only for member alternatives. Assertions inspect both the active type and stored values.

## Dependencies
The file includes `dap/variant.h`, `dap/typeof.h`, `dap/types.h`, and GoogleTest/GoogleMock. It depends on the typeinfo machinery for the custom object alternative.

## Integration Points
Variants matter to the serializer and protocol system because some DAP fields are union-like. Even though this file does not touch sessions directly, it validates the container semantics that higher-level type descriptors can rely on.

## Risks
The tests cover a small variant arity and do not probe copy/move corner cases, visitation-like behavior, or serialization of variants. A regression in custom-type storage layout could still escape if it preserves the simple operations tested here.

## Test/Build Signals
This is the direct signal for dap variant basics. Successful test execution confirms type selection and storage semantics for the covered alternative set.
