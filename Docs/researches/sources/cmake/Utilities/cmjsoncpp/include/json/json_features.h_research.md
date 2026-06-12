# Research: sources/cmake/Utilities/cmjsoncpp/include/json/json_features.h

## Purpose
`json_features.h` defines the legacy `Json::Features` configuration object that controls permissiveness choices for the deprecated `Reader` API and related compatibility paths.

## Important APIs/Data Structures
- `class Json::Features` contains four public booleans:
  - `allowComments_`
  - `strictRoot_`
  - `allowDroppedNullPlaceholders_`
  - `allowNumericKeys_`
- Static factories:
  - `Features::all()`
  - `Features::strictMode()`
- Default constructor initializes the object to "all features" semantics.

## Control Flow
- The class itself is a passive data holder, but the static factories define two canonical configuration modes:
  - permissive mode with comments and non-strict root handling,
  - strict JSON-spec-oriented mode.
- Reader code consumes these booleans to decide whether comments, scalar roots, dropped null placeholders, and numeric keys are acceptable during parsing.

## Dependencies
- Includes `forwards.h` when not in amalgamated mode.
- Uses `JSON_API` for symbol visibility.

## Integration Points
- `Reader` in `reader.h` accepts a `Features` object in its constructor.
- Newer `CharReaderBuilder` settings overlap conceptually with this class, making it mainly a legacy compatibility layer in the public API.

## Risks
- Public mutable data members make the structure easy to use but leave little room for invariant enforcement.
- Because it coexists with builder-based configuration, behavior drift between `Features` and `CharReaderBuilder` defaults is a maintenance risk.

## Test/Build Signals
- The class comments explicitly label it as reader/writer configuration and point to standard-conformance tradeoffs, so parser tests should include strict vs permissive mode differences.
- Its small size means most validation is indirect through parsing behavior rather than through direct unit logic here.
