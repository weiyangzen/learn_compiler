# Research: sources/cmake/Source/cmJSONState.h

## Purpose
Declares the JSON parse-state object that stores a file's document text, traversal stack, and accumulated parse/schema errors.

## Important APIs/Data Structures
- `Location` stores line and column.
- Nested `Error` stores either a location-aware or plain error message.
- Public fields `parseStack`, `errors`, `doc`, and `allowComments` are intentionally exposed for helper-layer use.
- Methods provide stack manipulation, contextual error rendering, and lookup of sibling keys/values after a named stack entry.

## Control Flow
The type is both constructor-driven for initial parse and mutation-driven during schema validation. Helpers push/pop keys while descending the JSON tree and append errors as validation fails.

## Dependencies
Depends on `<cstddef>`, `<string>`, `<utility>`, `<vector>`, and forward-declares `Json::Value`.

## Integration Points
It is the shared state object threaded through all `cmJSONHelper` callbacks in this subset.

## Risks
The public mutable fields make it easy for helper code to misuse stack/error state. `allowComments` is a loose policy toggle that affects extra-field handling for `$comment`.

## Test/Build Signals
Tests should validate stack-sensitive helpers like `key()` and `value_after()` in addition to error accumulation behavior.
