# Research: sources/cmake/Utilities/cmcppdap/src/json_serializer.h

## Purpose
This header is the backend-selection shim for JSON support. It maps compile-time configuration macros to a concrete serializer/deserializer implementation and exports consistent `dap::json::Serializer` and `Deserializer` aliases.

## Important APIs/Data Structures
- Conditional includes for:
  - `nlohmann_json_serializer.h`
  - `rapid_json_serializer.h`
  - `jsoncpp_json_serializer.h`
- Public aliases:
  - `using Deserializer = ...`
  - `using Serializer = ...`

## Control Flow
There is no runtime branching. Preprocessor selection determines which backend is compiled and exposed. If no known backend macro is defined, compilation fails with `#error`.

## Dependencies
- Depends on one of the backend headers based on `CPPDAP_JSON_*` macros.

## Integration Points
- [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) targets these aliases so the same tests run against the configured backend.
- All higher-level code can stay backend-agnostic by including this file instead of a concrete serializer.

## Risks
- Behavior differences between backends are intentionally hidden behind aliases, so backend-specific quirks can surface only in tests or production.
- RapidJSON support is referenced here but not part of the listed source subset, so subset-only reasoning cannot validate that branch.

## Test/Build Signals
- Compile success confirms the configured backend macro is set consistently.
- [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) is the direct verification layer.
