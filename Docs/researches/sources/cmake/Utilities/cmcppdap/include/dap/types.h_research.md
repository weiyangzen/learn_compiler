# Research: sources/cmake/Utilities/cmcppdap/include/dap/types.h

## Purpose
This header defines the fundamental value vocabulary used across `cmcppdap`. It wraps primitive JSON-like types in DAP-specific aliases and thin classes so the library can attach custom type metadata consistently.

## Important APIs/Data Structures
- `using string = std::string`
- `class boolean`: wrapper around `bool`, defaulting to `false`.
- `class integer`: wrapper around signed 64-bit integers, defaulting to `0`.
- `class number`: wrapper around `double`, defaulting to `0.0`.
- `template <typename T> using array = std::vector<T>`
- `using object = std::unordered_map<string, any>`
- `using null = std::nullptr_t`

## Control Flow
There is no runtime algorithm here. The wrapper classes mainly provide implicit conversion and assignment operators so serializers and tests can treat them like primitives while keeping distinct `TypeOf<>` specializations.

## Dependencies
- Local: `any.h`, `optional.h`, `variant.h`.
- STL: `unordered_map`, `vector`.
- C headers: `stdint.h`.

## Integration Points
- All protocol structs in `protocol.h` are assembled from these building blocks.
- JSON serializers implement primitive/object handling directly against these wrappers.
- `any`, `variant`, and `optional` compose with these types to represent richer protocol payloads.

## Risks
- Implicit conversion operators make the wrappers convenient but also reduce type friction; accidental narrowing or overload ambiguity is possible in consumer code.
- `object` stores `any`, so nested values are runtime-typed and can hide schema mistakes until serialization or inspection time.

## Test/Build Signals
- [any_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/any_test.cpp) and [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) exercise these wrappers heavily.
- The lack of standalone tests here is acceptable because nearly every higher-level component compiles and executes through these types.
