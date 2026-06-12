# Research: sources/cmake/Source/cmInstrumentationQuery.cxx

## Purpose
Implements JSON parsing for instrumentation query files, translating schema fields into option/hook/callback collections and validating them against string tables.

## Important APIs/Data Structures
- `OptionString` and `HookString` define the wire-format names used in JSON.
- `EnumHelper(...)` converts JSON strings into enum values and reports precise parse errors.
- `QueryRootHelper` is a `cmJSONHelperBuilder::Object<QueryJSONRoot>` schema describing `version`, `options`, `hooks`, and `callbacks`.
- `ReadJSON(...)` parses a file through `cmJSONState` and merges results into caller-provided sets/vectors.

## Control Flow
The file builds reusable JSON helper objects at static scope. `ReadJSON` constructs a fresh `cmJSONState`, aborts early on low-level JSON parse errors, validates the root object against the query schema, then moves parsed vectors into the caller's sets/callback list.

## Dependencies
Depends on `cmJSONHelpers`, `cmJSONState`, JsonCpp, and `cmStringAlgorithms`.

## Integration Points
This is the schema layer used by `cmInstrumentation::ReadJSONQuery`. It converts raw query files from build/user/generated directories into normalized in-memory state.

## Risks
Schema version enforcement is delegated to the parsed integer field rather than an explicit semantic check here, so callers must interpret it appropriately. Error paths write to both `std::cerr` and the returned `errorMessage`, which may be redundant.

## Test/Build Signals
Useful tests include invalid enum strings, missing required `version`, extra root fields with `allowExtra=false`, and merging of multiple query files into one option/hook state set.
