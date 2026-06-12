# Research: sources/cmake/Utilities/cmjsoncpp/include/json/forwards.h

## Purpose
`forwards.h` provides forward declarations and lightweight type aliases for the JsonCpp public API so consumers can reference core classes without including the heavier full definitions.

## Important APIs/Data Structures
- Forward declarations for writer-side classes:
  - `StreamWriter`, `StreamWriterBuilder`, `Writer`, `FastWriter`, `StyledWriter`, `StyledStreamWriter`
- Forward declarations for reader-side classes:
  - `Reader`, `CharReader`, `CharReaderBuilder`
- Forward declaration for `Features`.
- Value-layer declarations:
  - `using ArrayIndex = unsigned int`
  - `StaticString`, `Path`, `PathArgument`, `Value`, `ValueIteratorBase`, `ValueIterator`, `ValueConstIterator`

## Control Flow
- This header has no runtime control flow; it reduces include cost and dependency fan-out at compile time.
- It conditionally includes `config.h` unless building an amalgamated header, so the basic configuration and `JSON_API` context remain available.

## Dependencies
- Depends on `config.h` for core type and macro definitions.
- Is itself depended on by `value.h` and `json_features.h`.

## Integration Points
- Used where API declarations only need names, not full class layouts.
- `value.h` includes it and then provides the actual definitions of the forward-declared classes, making this a foundational layering header.
- Consumer code can include this header to cut compilation costs when holding pointers/references to JsonCpp types.

## Risks
- Forward declarations must stay synchronized with the actual class set in the defining headers or consumers can encounter confusing compile errors.
- `ArrayIndex` is fixed here, so changing its underlying type would be an API-level breaking change with broad ripple effects.

## Test/Build Signals
- This file mainly influences compile-time dependency health rather than runtime behavior.
- Successful separate compilation of code that uses only pointers/references to JsonCpp types is an implicit build signal that these declarations are accurate.
