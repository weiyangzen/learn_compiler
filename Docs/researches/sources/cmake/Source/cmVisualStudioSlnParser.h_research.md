# Research: sources/cmake/Source/cmVisualStudioSlnParser.h

## Purpose
Declares the Visual Studio solution parser interface used to read `.sln` files into `cmSlnData`. The header exposes parse result reporting, supported data-group masks, and the high-level parsing entry points while hiding the parser state machine behind nested forward declarations.

## Important APIs/Data Structures
- `enum ParseResult` distinguishes success, external input failures, and internal-state failures.
- `enum DataGroup` plus `using DataGroupSet = std::bitset<DataGroupCount>` define the selectively parsed solution sections.
- `Parse`, `ParseFile`, `GetParseResult`, `GetParseResultLine`, and `GetParseHadBOM` form the public API.
- `ResultData`, `State`, and `ParsedLine` are internal helpers declared for the implementation.

## Control Flow
The header defines a two-stage parsing contract: callers invoke `Parse` or `ParseFile`, and then inspect the stored result fields through getters. The protected helpers show the implementation split between BOM handling, line classification, tag parsing, and value parsing.

## Dependencies
- `<bitset>` for the `DataGroupSet` mask.
- `cm/string_view` for tag parsing helper signatures.
- A forward declaration of `cmSlnData`, keeping the parser API lightweight.

## Integration Points
The static `DataGroup*` constants are the coordination surface for any caller that wants a reduced parse. `cmSlnData` is the output model, and consumers use the result getters to decide whether parsing succeeded and where failures occurred.

## Risks
The API shape makes `Projects` mandatory in supported data-group sets, which is surprising from the type names alone. Because `State` and `ParsedLine` are private to the implementation, extension points for alternate line handling or partial reuse are intentionally limited.

## Test/Build Signals
Compilation of this header depends on `cmVisualStudioSlnParser.cxx` defining all static `DataGroupSet` constants and nested types consistently. API-level tests should validate error reporting, BOM detection, and data-group masking through the public methods only.
