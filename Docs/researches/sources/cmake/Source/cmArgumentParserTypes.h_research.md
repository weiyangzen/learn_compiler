# Research: sources/cmake/Source/cmArgumentParserTypes.h

## Purpose
Defines the marker wrapper types `Maybe`, `MaybeEmpty`, and `NonEmpty` that encode parser expectations about presence and emptiness. They let parser bindings express semantics without introducing separate runtime metadata structures.

## Important APIs/Data Structures
- Exposes or references `ArgumentParser`.
- Exposes or references `Maybe`.
- Exposes or references `Maybe<std::string>`.
- Exposes or references `MaybeEmpty`.
- Exposes or references `MaybeEmpty<std::vector<std::string>>`.
- Exposes or references `MaybeEmpty<std::vector<T>>`.

## Control Flow
There is essentially no runtime control flow here. The file specializes wrappers for `std::string` and `std::vector<...>` so parser overload resolution can distinguish optional single values, optional empty collections, and required non-empty values.

## Dependencies
- Includes `cmConfigure.h`.

## Integration Points
Integrated as shared parsing infrastructure. Many command implementations bind keywords and positional arguments against these types and then use the produced parse result to drive validation.

## Risks
These wrappers are deceptively small but foundational; a type-layout or inheritance change would affect every parser overload that depends on them. Misuse can also lead to surprising implicit conversions because the wrappers inherit from underlying STL types.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmArgumentParserTypes.h` with about 91 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 91 lines; it contributes via compilation rather than standalone execution. Includes `cmConfigure.h` to inherit the project's configuration macros.
