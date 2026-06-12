# Research: sources/cmake/Utilities/cmcppdap/src/traits_test.cpp

## Purpose
This file verifies the dap traits utilities that introspect handler signatures. It is compile-time heavy and exists to protect template machinery used when registering request, event, and sent handlers with ergonomic callable types.

## Important APIs/Data Structures
The tests target `dap::traits::ParameterType`, `HasSignature`, and `CompatibleWith`. They use free functions, methods, const methods, static methods, `std::function`, and lambdas with related types `S` and derived `E`.

## Control Flow
Each test body mostly exists to host `static_assert` checks. The suite proves parameter extraction across callable forms, exact signature matching, and compatibility rules where a callable accepting a derived type can satisfy an interface expecting a base-typed argument in the specific direction encoded by `CompatibleWith`.

## Dependencies
The file includes `dap/traits.h`, GoogleTest, and GoogleMock. It depends on template metaprogramming definitions in the dap public API rather than any transport or protocol code.

## Integration Points
These traits underpin the generic `Session::registerHandler` and `registerSentHandler` overloads exercised in `session_test.cpp`, where plain functions and static methods are registered without explicit typeinfo wiring.

## Risks
Coverage is compile-time only and focuses on representative callable forms, so unusual functors or cv/ref-qualified call operators may still be edge cases. Since template diagnostics can be hard to read, regressions here can significantly degrade API usability even when runtime code is unchanged.

## Test/Build Signals
This file is itself the main signal. If the static assertions compile and the test binary links, the callable-introspection layer is behaving as expected for the covered cases.
