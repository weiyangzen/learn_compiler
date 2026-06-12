# Research: sources/cmake/Source/cmInstrumentationQuery.h

## Purpose
Declares the parsed representation of an instrumentation query file and the enums/string tables that define the supported query surface.

## Important APIs/Data Structures
- `enum Option` lists `StaticSystemInformation`, `DynamicSystemInformation`, `CDashSubmit`, `CDashVerbose`, and `Trace`.
- `enum Hook` lists post-generate/build/test/install/workflow hook points plus `PrepareForCDash` and `Manual`.
- `QueryJSONRoot` stores vectors of parsed options, hooks, callbacks, and the integer version.
- `ReadJSON(...)` parses a file into caller-provided collections while retaining `queryRoot` and `parseState`.

## Control Flow
The header models parsing as a reusable object with retained parse state, not just a free function. A caller creates an instance, calls `ReadJSON`, and then uses the merged output collections.

## Dependencies
Depends on `cmJSONState.h`, `<set>`, `<string>`, and `<vector>`.

## Integration Points
It is the contract between low-level JSON helpers and the higher-level instrumentation service.

## Risks
Because the type retains `queryRoot` and `parseState`, callers reusing an instance should understand that prior state may persist until overwritten by the next parse.

## Test/Build Signals
Tests should validate enum-string table stability and the shape of parsed `QueryJSONRoot`.
