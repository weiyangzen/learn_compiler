# Research: sources/cmake/Source/CTest/cmCTestResourceSpec.h

## Purpose
This header defines the parsed representation of a CTest resource specification file and the error helpers used when validating that JSON schema.

## Important APIs/Data Structures
- `cmCTestResourceSpec::Resource` stores `Id` and `Capacity`.
- `cmCTestResourceSpec::Socket` groups resources by type: `std::map<std::string, std::vector<Resource>> Resources`.
- `LocalSocket` is the top-level resource inventory currently exposed by the schema.
- `parseState` retains JSON parse/validation errors.
- `ReadFromJSONFile` is the only parsing API.
- Namespace `cmCTestResourceSpecErrors` provides reusable error callbacks for missing files, invalid versions, invalid roots, invalid sockets, invalid resource types, and invalid resource objects.

## Control Flow
- Consumers read a file into the object, then inspect `LocalSocket` and `parseState` to decide whether scheduling can proceed.
- Equality operators allow callers or tests to compare entire parsed specs, sockets, or individual resources.

## Dependencies
- Depends on `cmJSONState` and JsonCpp forward declarations.
- Uses standard maps and vectors for a stable, serializable in-memory model.

## Integration Points
- Parsed specs feed directly into `cmCTestResourceAllocator`.
- Error lambdas are designed to be passed into helper-builder code in the implementation file, keeping schema diagnostics consistent.

## Risks
- The model only exposes `LocalSocket`; if the schema grows beyond that, this API will need extension.
- Because parse errors are stored in mutable state on the object, callers should not assume thread safety or reentrancy.

## Test/Build Signals
- Richly named error callbacks make negative-path regression tests readable and precise.
- The compact value-type design supports direct comparison in parser unit tests.
