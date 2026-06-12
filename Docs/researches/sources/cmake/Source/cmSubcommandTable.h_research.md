# Research: sources/cmake/Source/cmSubcommandTable.h

## Purpose
`cmSubcommandTable.h` declares a lightweight dispatch helper for mapping subcommand names to command handler functions. It provides a generic mechanism reused by command implementations that expose multiple named modes.

## Important APIs/Data Structures
- `using Command = bool (*)(std::vector<std::string> const&, cmExecutionStatus&);`
  - handler signature expected by the dispatcher.
- `using Elem = std::pair<cm::string_view, Command>;`
- `using InitElem = std::pair<cm::static_string_view, Command>;`
  - initializer type prefers static string storage for safe view lifetimes.
- `cmSubcommandTable(std::initializer_list<InitElem> init);`
- `bool operator()(cm::string_view key, std::vector<std::string> const& args, cmExecutionStatus& status) const;`
- Private storage: `std::vector<Elem> Impl`.

## Control Flow
- The header contains no executable logic, but the type layout establishes the intended flow:
  - construct from static name/function pairs,
  - perform repeated lookups through `operator()`.
- The distinction between `InitElem` and `Elem` shows that the class normalizes initializer input into an internal dynamic vector.

## Dependencies
- `cm/string_view` and `cmext/string_view` for view-based keys and static string literal helpers.
- Forward declaration of `cmExecutionStatus`.
- Standard containers and utility headers for vector and pair storage.

## Integration Points
- Designed to sit inside command implementation files as a local static table.
- The handler signature matches the common CMake command function pattern, so adoption cost is low for existing command code.
- `cm::static_string_view` in initialization is an integration hint that keys are expected to be compile-time literals rather than dynamically allocated strings.

## Risks
- Function-pointer dispatch keeps the interface simple but makes it harder to capture per-table state; callers must encode all needed state elsewhere.
- The API does not prevent duplicate keys in the initializer list; behavior would then depend on sort order and lower-bound resolution.
- Since `Elem` stores `cm::string_view`, accidental initialization from non-static storage would create dangling references.

## Test/Build Signals
- The header is compact and header-only from the caller's perspective, which supports broad reuse without heavy compile penalties.
- Use of `cm::static_string_view` is a build-time safety signal aimed at preventing invalid view lifetimes.
- Any tests of this class should focus on duplicate keys, unknown-key diagnostics, and exact dispatch fidelity.
